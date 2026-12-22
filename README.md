# ChRIS on OpenShift, with Ansible

This repository installs [ChRIS](https://chrisproject.org), the open-source medical image analysis
platform, on Red Hat OpenShift. One command deploys the whole stack, checks it, and runs a real
plugin to prove that it works.

It supports two kinds of cluster:

| Target | What it is | Use it for |
|---|---|---|
| **OpenShift Local** (`crc`) | A single-node OpenShift in a virtual machine on your own computer | Trying ChRIS and testing changes to these playbooks |
| **OpenShift on OCI** | A real cluster on Oracle Cloud Infrastructure | Shared and production use |

The same playbooks serve both. Only the settings file (the *inventory*) differs.

> **Status:** tested end to end on OpenShift Local 5.0.3 with Helm 4. The OCI path has been
> tested against simulated OCI and Kubernetes APIs only; do its first run in a test compartment.

---

## Contents

1. [Background: Kubernetes, OpenShift and crc](#1-background-kubernetes-openshift-and-crc)
2. [What gets installed](#2-what-gets-installed)
3. [Install the tools on your computer](#3-install-the-tools-on-your-computer)
4. [Path A: OpenShift Local on your computer](#4-path-a-openshift-local-on-your-computer)
5. [Path B: OpenShift on OCI](#5-path-b-openshift-on-oci)
6. [Use ChRIS](#6-use-chris)
7. [Day-to-day operations](#7-day-to-day-operations)
8. [Configuration reference](#8-configuration-reference)
9. [Troubleshooting](#9-troubleshooting)
10. [Known issues in the upstream chart](#10-known-issues-in-the-upstream-chart)
11. [Before you put patient data on it](#11-before-you-put-patient-data-on-it)
12. [Repository layout](#12-repository-layout)

---

## 1. Background: Kubernetes, OpenShift and crc

- **Kubernetes** runs applications in containers across one or more machines. You describe what
  should run, and it starts the containers, restarts them when they crash and connects them.
- **OpenShift** is Red Hat's product built on Kubernetes. It adds web addresses for apps
  (*Routes*), stricter security by default, a web console and its own command, `oc`, which does
  everything `kubectl` does and more.
- **`crc`** is the command for **OpenShift Local** (formerly CodeReady Containers). It creates one
  virtual machine on your computer that contains a complete single-node OpenShift cluster.

|  | Plain Kubernetes | OpenShift |
|---|---|---|
| On your computer | minikube | OpenShift Local (`crc`) |
| On Oracle Cloud | OKE | OpenShift on OCI |

ChRIS itself only needs Kubernetes. These playbooks target OpenShift because they use Routes and
OpenShift's security model.

## 2. What gets installed

```
                    https://chris.<apps domain>        https://chris-api.<apps domain>
                               |                                   |
                       OpenShift router (TLS ends here) -----------+
                               |                                   |
                        ChRIS web UI                        CUBE (API server)
                                                                   |
           +-----------+-----------+-----------+-------------------+
           |           |           |           |                   |
      PostgreSQL   RabbitMQ      NATS        cache        workers (Celery)
       (block)      (block)                                        |
                                                                 pfcon
                                                                   |
                                                    plugin Jobs (one per plugin run)

        CUBE, its workers, pfcon and every plugin Job share one ReadWriteMany volume.
```

| Component | Source |
|---|---|
| CUBE, pfcon, PostgreSQL, RabbitMQ, NATS, cache | Helm chart `chris` 1.2.0 (CUBE 6.12.0, pfcon 6.0.7) |
| Web UI | Helm chart `chris-ui` 1.0.0-alpha.2 |
| Shared volume | OCI File Storage (OCI) or the cluster's own storage class (OpenShift Local) |
| Database and queue volumes | OCI block volumes, or the cluster's storage class |
| Credentials | Generated once into the Secret `chris-credentials` |
| Network | TLS at the OpenShift router; a NetworkPolicy admits only the router and the namespace |

All ChRIS pods run under OpenShift's default `restricted-v2` security constraints.

## 3. Install the tools on your computer

You run the playbooks from a Linux or macOS machine (the *control node*). It needs:

| Tool | Why | Check |
|---|---|---|
| Python 3.10+ | Runs Ansible | `python3 --version` |
| Helm 3 or 4 | Installs the charts | `helm version --short` |
| `oc` | Talks to OpenShift (optional, but handy) | `oc version --client` |
| unzip, git | Getting this repository | |

### 3.1 Get this repository

```shell
git clone <this repository's URL> chris-openshift-ansible
cd chris-openshift-ansible
```

### 3.2 Install Helm

```shell
# Ubuntu
sudo snap install helm --classic

# Any Linux or macOS
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

### 3.3 Install Ansible and its collections

Use a virtual environment, so nothing touches your system Python. If you use conda, its `base`
environment works too, but a venv keeps things separate.

```shell
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml -p .ansible/collections
```

Run `. .venv/bin/activate` again in every new terminal before using the playbooks.

### 3.4 Install `oc`

- **OpenShift Local:** `crc` brings its own matching `oc`; see step 4.4.
- **A remote cluster:** download the client for your cluster's version from
  `https://mirror.openshift.com/pub/openshift-v4/clients/ocp/` (file `openshift-client-linux.tar.gz`),
  unpack it and put `oc` in `~/.local/bin`.

---

## 4. Path A: OpenShift Local on your computer

### 4.1 Check your machine

| Resource | Needed for OpenShift plus ChRIS |
|---|---|
| CPU | 8 cores |
| Memory | 32 GB free |
| Disk | 80 GB free, preferably more |
| Virtualization | KVM (Linux), Hyper-V (Windows) or the macOS hypervisor |

On Linux:

```shell
nproc; free -h; df -h ~
ls -l /dev/kvm                      # must exist
virsh -c qemu:///system list --all  # libvirt works, and no old "crc" machine is listed
```

If an old `crc` machine is listed, remove it with `crc delete` before going further.

### 4.2 Download OpenShift Local

1. Go to `https://console.redhat.com/openshift/create/local` and sign in (a Red Hat account is free).
2. Download **OpenShift Local** for your operating system into `~/Downloads`.
3. Download the **pull secret** and save it as `~/pull-secret.txt`. Treat it like a password.

### 4.3 Install and start it

```shell
cd ~/Downloads
tar -xf crc-linux-amd64.tar.xz
mkdir -p ~/.local/bin
cp crc-linux-*-amd64/crc ~/.local/bin/
echo 'export PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc
export PATH=$HOME/.local/bin:$PATH
crc version

crc config set cpus 8
crc config set memory 32768
crc config set disk-size 80
crc setup
crc start --pull-secret-file ~/pull-secret.txt
```

- `crc setup` asks for your sudo password and downloads several GB.
- If it adds you to the `libvirt` group, log out and back in, then run `crc setup` again.
- On Ubuntu, install `virtiofsd` first: `sudo apt install virtiofsd`.
- The first `crc start` takes a while. It ends by printing the console address and the
  `kubeadmin` and `developer` passwords; `crc console --credentials` shows them again.

If something fails here, see [Troubleshooting](#91-openshift-local).

### 4.4 Connect to the cluster

Do this in each new terminal:

```shell
eval $(crc oc-env)
export KUBECONFIG=~/.crc/machines/crc/kubeconfig
oc get clusterversion
oc get storageclass
```

`oc get clusterversion` should print a version (4.x or 5.x) with `AVAILABLE True`, and
`oc get storageclass` should list `crc-csi-hostpath-provisioner (default)`.

### 4.5 Make the ChRIS addresses reachable

`crc` resolves `*.apps-crc.testing` on most systems already. To be safe, add the two ChRIS names:

```shell
echo "127.0.0.1 chris-api.apps-crc.testing chris.apps-crc.testing" | sudo tee -a /etc/hosts
```

### 4.6 Deploy ChRIS

```shell
cd ~/chris-openshift-ansible
. .venv/bin/activate
ansible-playbook -i inventories/crc/hosts.yml playbooks/site.yml
```

Always pass `-i inventories/crc/hosts.yml`; without it the playbooks use the OCI settings.

The step *Install or upgrade the ChRIS chart* stays quiet for a long time on the first run, while
images download (up to 45 minutes). To watch, in a second terminal:

```shell
export KUBECONFIG=~/.crc/machines/crc/kubeconfig
oc get pods -n chris -w
```

`Init` and `ContainerCreating` for several minutes are normal. `ImagePullBackOff`,
`CrashLoopBackOff` or `Error` are not; see [Troubleshooting](#9-troubleshooting).

A successful run ends with `ChRIS ran a plugin end to end.` and prints the URLs. Continue with
[Use ChRIS](#6-use-chris).

---

## 5. Path B: OpenShift on OCI

### 5.1 Get an OpenShift cluster on OCI

These playbooks do not create the cluster. Use Oracle's Terraform stack,
[oracle-quickstart/oci-openshift](https://github.com/oracle-quickstart/oci-openshift), with Red Hat's
Assisted Installer or Agent-based Installer. Besides the cluster, it installs the OCI CSI drivers,
the `oci-bv` storage class and the File Storage driver that ChRIS uses.

You need:

- A kubeconfig with **cluster-admin** on that cluster. The playbooks create a namespace, a
  PersistentVolume and, briefly, a binding to the `anyuid` security constraint.
- About 4 CPUs and 10 GiB of memory free on the workers, plus what your plugins need.
- Outbound internet from the cluster to ghcr.io, docker.io, quay.io, docker.dragonflydb.io,
  registry.access.redhat.com and cube.chrisproject.org.

Check access:

```shell
export KUBECONFIG=/path/to/kubeconfig
oc get clusterversion
oc auth can-i '*' '*' --all-namespaces    # must print "yes"
oc get storageclass                        # should include oci-bv
```

### 5.2 Set up OCI access

The playbooks create the shared file system themselves, using the OCI Python SDK.

1. Install and configure the OCI CLI, which writes `~/.oci/config`:

   ```shell
   pip install oci-cli
   oci setup config
   ```

   Upload the public key it creates in the OCI Console under your user's **API keys**.
   On an OCI instance you can use instance principals instead (`oci_fss_auth_type: instance_principal`).

2. Ask your OCI administrator for these policies for your group:

   ```
   Allow group <group> to manage file-family in compartment <compartment>
   Allow group <group> to use virtual-network-family in compartment <compartment>
   Allow group <group> to manage network-security-groups in compartment <compartment>
   ```

3. Collect three values from the OCI Console:

   | Value | Where |
   |---|---|
   | Compartment OCID | Identity > Compartments |
   | Availability domain, such as `Uocm:US-ASHBURN-AD-1` | Any instance of the cluster, *Availability domain* |
   | Subnet OCID for the mount target | Networking > VCN > Subnets. With Oracle's stack, use `private_ocp` |

### 5.3 Fill in the settings

Edit `inventories/oci/group_vars/all/main.yml` and replace every `CHANGEME`:

```yaml
oci_fss_compartment_id: "ocid1.compartment.oc1..aaaa..."
oci_fss_availability_domain: "Uocm:US-ASHBURN-AD-1"
oci_fss_subnet_id: "ocid1.subnet.oc1..aaaa..."
# Other subnets with worker nodes, e.g. private_bare_metal:
oci_fss_extra_client_cidrs: []
```

Add a Docker Hub login before the first run. Docker Hub limits anonymous pulls, and all your nodes
share one NAT address:

```shell
cp inventories/oci/group_vars/all/vault.yml.example inventories/oci/group_vars/all/vault.yml
$EDITOR inventories/oci/group_vars/all/vault.yml      # fill in chris_registry_auths
ansible-vault encrypt inventories/oci/group_vars/all/vault.yml
```

`vault.yml` is in `.gitignore`. Never commit it unencrypted.

### 5.4 Deploy ChRIS

```shell
. .venv/bin/activate
export KUBECONFIG=/path/to/kubeconfig
ansible-playbook -i inventories/oci/hosts.yml playbooks/site.yml --ask-vault-pass
```

Leave out `--ask-vault-pass` if you have no `vault.yml`. The run:

1. creates a File Storage file system, a mount target, an export limited to the worker subnets and
   a network security group opening the NFS ports;
2. creates the namespace, NetworkPolicy, PersistentVolume and claim, and makes the volume writable;
3. generates the credentials and installs both charts;
4. checks the API and UI, uploads a file and runs `pl-dircopy` on it.

### 5.5 Hostnames and certificates

By default ChRIS gets `chris-api.<apps domain>` and `chris.<apps domain>` with the router's own
certificate. For your own names and a trusted certificate:

```yaml
chris_api_host: chris-api.example.org
chris_ui_host: chris.example.org
chris_route_tls:
  termination: edge
  insecureEdgeTerminationPolicy: Redirect
  certificate: "{{ lookup('file', 'certs/chris.crt') }}"
  key: "{{ lookup('file', 'certs/chris.key') }}"
  caCertificate: "{{ lookup('file', 'certs/ca.crt') }}"
```

Point DNS for both names at the cluster's ingress load balancer.

---

## 6. Use ChRIS

| | OpenShift Local | OCI |
|---|---|---|
| Web UI | `https://chris.apps-crc.testing` | `https://chris.<apps domain>` |
| API | `https://chris-api.apps-crc.testing/api/v1/` | `https://chris-api.<apps domain>/api/v1/` |
| Admin user | `chris` | `chris` |

Show the admin password:

```shell
oc get secret -n chris chris-credentials -o jsonpath='{.data.superuser_password}' | base64 -d; echo
```

With the router's self-signed certificate, **open the API address in your browser first and
accept the warning**, then open the web UI. Otherwise the UI cannot reach the API.

New accounts are off by default (`chris_allow_signup: false`). Create users as the admin, or turn
sign-up on for a test deployment.

To call the API from a script:

```shell
curl -k -u chris:<password> -H 'Accept: application/json' https://chris-api.apps-crc.testing/api/v1/
```

---

## 7. Day-to-day operations

All commands assume the virtual environment is active and `KUBECONFIG` is set.
Replace `<inv>` with `crc` or `oci`.

| Task | Command |
|---|---|
| Deploy, or apply changed settings | `ansible-playbook -i inventories/<inv>/hosts.yml playbooks/site.yml` |
| Run one part only | add `--tags oci`, `namespace`, `storage`, `backend`, `ui` or `verify` |
| Check health and run the plugin test | `ansible-playbook -i inventories/<inv>/hosts.yml playbooks/verify.yml` |
| Uninstall, keep data and credentials | `ansible-playbook -i inventories/<inv>/hosts.yml playbooks/teardown.yml` |
| Delete everything, data included | `... playbooks/teardown.yml -e chris_delete_data=true -e chris_delete_confirm=chris` |
| Watch the pods | `oc get pods -n chris -w` |
| Logs of the API | `oc logs -n chris deploy/chris-server` |
| Logs of pfcon (plugin jobs) | `oc logs -n chris deploy/chris-pfcon` |

`site.yml` is safe to run again: a second run changes nothing unless settings changed.

**Upgrading ChRIS:** change `chris_chart_version` and run `site.yml`. An upgrade migrates the
database, so back up first ([section 11](#11-before-you-put-patient-data-on-it)).

**OpenShift Local:**

| Task | Command |
|---|---|
| Is it running? | `crc status` |
| Stop it (keeps everything) | `crc stop` |
| Start it again | `crc start` |
| Open the web console | `crc console` |
| Show the logins | `crc console --credentials` |
| Erase the cluster and ChRIS | `crc delete` |

ChRIS is only reachable while `crc` runs, and only from your computer.

---

## 8. Configuration reference

Every option, with its default and an explanation, is in:

- `roles/chris/defaults/main.yml` — ChRIS, storage, credentials, routes, verification
- `roles/oci_fss/defaults/main.yml` — OCI File Storage

Set options in your inventory (`inventories/<inv>/group_vars/all/main.yml`) or once with
`-e name=value`. The ones most often changed:

| Variable | Default | Purpose |
|---|---|---|
| `chris_namespace` | `chris` | Namespace for everything |
| `chris_api_host`, `chris_ui_host` | under the apps domain | Hostnames |
| `chris_route_tls` | router certificate | TLS settings of the Routes |
| `chris_chart_version` | `1.2.0` | ChRIS version |
| `chris_storebase_storage_class` / `chris_storebase_pv_source` | OCI sets the second | Shared volume; set exactly one |
| `chris_block_storage_class` | cluster default | Storage for PostgreSQL and RabbitMQ |
| `chris_postgres_size`, `chris_rabbitmq_size` | `50Gi` | Volume sizes |
| `chris_registry_auths` | `{}` | Registry logins, e.g. Docker Hub |
| `chris_allow_signup` | `false` | Let anyone create an account |
| `chris_core_plugins` | plugins 45, 169, 168 | Core plugins from cube.chrisproject.org |
| `chris_ui_enabled` | `true` | Deploy the web UI |
| `chris_smoke_test` | `true` | Run `pl-dircopy` at the end |
| `chris_extra_values` | `{}` | Any other value of the upstream chart |
| `oci_fss_extra_client_cidrs` | `[]` | Worker subnets besides the mount target's |
| `oci_fss_kms_key_id` | Oracle-managed key | Your own encryption key |

Passwords are generated on the first run and stored in the Secret `chris-credentials`. To choose
your own, set `chris_superuser_password` and friends (letters and digits only) in `vault.yml`
**before** the first run. The database, RabbitMQ and their cookies cannot be changed later by
redeploying; the playbook refuses if you try.

### Another platform

Copy `inventories/crc` and set `oci_fss_manage: false`, `chris_block_storage_class`, and one of:

```yaml
chris_storebase_storage_class: ocs-storagecluster-cephfs   # any ReadWriteMany class
```

```yaml
chris_storebase_pv_source:
  nfs: {server: 10.0.0.5, path: /export/chris}
```

---

## 9. Troubleshooting

### 9.1 OpenShift Local

| Symptom | Fix |
|---|---|
| `bind: address already in use` on 6443, 80 or 443 | Another cluster or web server uses the port. Find it with `sudo ss -tanp \| grep -E ':(80\|443\|6443)'`, stop it, then `crc stop && crc start`. |
| `Unable to find a satisfying virtiofsd` | `sudo apt install virtiofsd`. Or `crc config set enable-shared-dirs false`, `crc delete`, `crc start`. |
| `crc: command not found` | `export PATH=$HOME/.local/bin:$PATH` |
| User not in `libvirt` group | Log out and back in after `crc setup`, then run it again. |
| Old `oc` gives odd errors | Run `eval $(crc oc-env)` to use the version that matches the cluster. |
| Downloads fail or hang | If you are behind a proxy or VPN, set `crc config set http-proxy` and `https-proxy`. |

### 9.2 Deployment

| Symptom | Fix |
|---|---|
| `Set exactly one of chris_storebase_pv_source and chris_storebase_storage_class` | The inventory was not loaded. Check `-i inventories/<inv>/hosts.yml` and that `inventories/<inv>` exists. |
| `No inventory was parsed` | Wrong path after `-i`. |
| `The shared volume could not be mounted` (OCI) | A worker subnet is missing from `oci_fss_extra_client_cidrs`, or its security list blocks outbound NFS (TCP 111, 2048–2050; UDP 111, 2048). |
| `toomanyrequests` in pod events | Docker Hub's pull limit; add `chris_registry_auths`. |
| `duplicate entries for key [name="PFCON_USER"]` | Helm 4 with an old copy of this repository; update it. |
| `Not registered: pl-dircopy ...` | The core plugin addresses changed on cube.chrisproject.org; update `chris_core_plugins`. |
| Helm fails with no detail | Run again with `-e chris_no_log=false`. This prints passwords; don't share the output. |
| Certificate error during verification | Set `chris_verify_ca_file` to the CA of your Routes. |
| Pods stuck in `Pending` | Not enough CPU or memory: `oc describe pod -n chris <pod>`. On OpenShift Local, give `crc` more resources. |

### 9.3 Plugins

If the final test fails, or plugins don't run from the UI:

```shell
oc get pods,jobs -n chris
oc logs -n chris deploy/chris-pfcon --tail=50
oc get events -n chris --sort-by=.lastTimestamp | tail -20
```

---

## 10. Known issues in the upstream chart

The playbooks work around two bugs in `chris` chart 1.2.0. Remove the workarounds once fixed upstream.

1. **Duplicate environment variables.** The `create-incluster-cr` init container lists `PFCON_USER`
   and `PFCON_PASSWORD` twice. Helm 4's server-side apply rejects this, so the playbook passes
   `--server-side=false` when it finds Helm 4 (`roles/chris/tasks/backend.yml`).
2. **Wrong core plugin addresses.** The chart registers plugins 1, 2 and 3 from
   cube.chrisproject.org, which are now `pl-dymap`, `pl-shexec` and `pl-freesurfer`. The playbook
   overrides them with `pl-dircopy` (45), `pl-tsdircopy` (169) and `pl-topologicalcopy` (168).
   Deployments made before this fix also have those three unrelated plugins; they are harmless.

Also note that the web UI chart is an alpha release, and PostgreSQL, RabbitMQ and NATS use
`bitnamilegacy` images pinned by the chart, which no longer receive updates.

## 11. Before you put patient data on it

- **OpenShift Local is for testing only.** Never put patient data on it.
- **Backups are not included.** Schedule `pg_dump` of the database and File Storage snapshots, and
  take both before upgrading.
- **NFS traffic is not encrypted** between the workers and the mount target.
- **PFDCM, the PACS bridge, is off.** Its API has no login of its own, so it is not given a Route.
  Its DICOM listener needs its own exposure and a NetworkPolicy exception for your PACS.
- **Use an external, maintained database** for production instead of the `bitnamilegacy` image
  (`postgresql.enabled: false` and `postgresSecret` through `chris_extra_values`).
- Follow your organization's rules for PHI: access control, audit logging, encryption and network
  isolation of the cluster.

## 12. Repository layout

```
.
├── ansible.cfg                  Ansible settings (inventory, collections, fail on bad inventory)
├── requirements.txt             Python packages: ansible-core, kubernetes, oci
├── requirements.yml             Ansible collections: kubernetes.core, oracle.oci
├── inventories/
│   ├── crc/                     OpenShift Local settings
│   └── oci/                     OCI settings, plus vault.yml.example for secrets
├── playbooks/
│   ├── site.yml                 Deploy or update everything
│   ├── verify.yml               Health checks and plugin test
│   └── teardown.yml             Uninstall, optionally delete data
└── roles/
    ├── oci_fss/                 OCI File Storage, mount target, export, security group
    └── chris/
        ├── defaults/main.yml    Every option, documented
        ├── tasks/               preflight, namespace, storage, credentials, backend, ui, verify, smoke, absent
        └── templates/           Helm values, PersistentVolume, NetworkPolicy, storage preparation Job
```

### Developing

```shell
pip install ansible-lint yamllint
ansible-lint            # production profile
yamllint .
ansible-playbook playbooks/site.yml --syntax-check
```

Test changes on OpenShift Local before running them against OCI.
