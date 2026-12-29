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

> **Status:** tested end to end on OpenShift Local 5.0.3 with Helm 4: deployment, a plugin run,
> and a PACS query and retrieve from Orthanc through PFDCM and oxidicom. The OCI path has been
> tested against simulated APIs only; do its first run in a test compartment.

---

## Contents

1. [Background: Kubernetes, OpenShift and crc](#1-background-kubernetes-openshift-and-crc)
2. [What gets installed](#2-what-gets-installed)
3. [Install the tools on your computer](#3-install-the-tools-on-your-computer)
4. [Path A: OpenShift Local on your computer](#4-path-a-openshift-local-on-your-computer)
5. [Path B: OpenShift on OCI](#5-path-b-openshift-on-oci)
6. [Use ChRIS](#6-use-chris)
7. [PACS: PFDCM, oxidicom and Orthanc](#7-pacs-pfdcm-oxidicom-and-orthanc)
8. [Day-to-day operations](#8-day-to-day-operations)
9. [Configuration reference](#9-configuration-reference)
10. [Troubleshooting](#10-troubleshooting)
11. [Known issues in the upstream chart](#11-known-issues-in-the-upstream-chart)
12. [Before you put patient data on it](#12-before-you-put-patient-data-on-it)
13. [Repository layout](#13-repository-layout)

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

If something fails here, see [Troubleshooting](#101-openshift-local).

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

`crc` resolves `*.apps-crc.testing` on most systems already. To be safe, add the ChRIS names:

```shell
echo "127.0.0.1 chris-api.apps-crc.testing chris.apps-crc.testing chris-orthanc.apps-crc.testing chris-pfdcm.apps-crc.testing" | sudo tee -a /etc/hosts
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
`CrashLoopBackOff` or `Error` are not; see [Troubleshooting](#10-troubleshooting).

A successful run ends with `ChRIS ran a plugin end to end.` and `ChRIS retrieved an image from the
PACS.`, then prints the URLs. Continue with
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
4. restarts any pod whose configuration changed (the chart itself does not);
5. checks the API and UI, uploads a file and runs `pl-dircopy` on it.

PACS is off by default on OCI; see [section 7](#7-pacs-pfdcm-oxidicom-and-orthanc).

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

## 7. PACS: PFDCM, oxidicom and Orthanc

ChRIS can search a hospital PACS and pull studies into its own storage. Three parts do this:

| Part | Role |
|---|---|
| **PFDCM** | Receives queries from ChRIS and the web UI, and sends DICOM C-FIND and C-MOVE requests to the PACS |
| **oxidicom** | DICOM receiver (AE title `ChRIS`, port 11111). The PACS sends the images here, and oxidicom writes them into ChRIS's storage |
| **Orthanc** | An open-source PACS, deployed in the cluster for testing |

```
 ChRIS UI ──> CUBE ──> PFDCM ──C-FIND / C-MOVE──> PACS (Orthanc)
                                                     │ C-STORE
               CUBE <── oxidicom <───────────────────┘
```

### 7.1 Turn it on

The OpenShift Local inventory already has all three on. Elsewhere, set:

```yaml
chris_pfdcm_enabled: true      # PFDCM and oxidicom
chris_orthanc_enabled: true    # Orthanc test PACS, needs PFDCM
chris_orthanc_route: true      # Orthanc's web interface on a Route, for uploading test images
chris_pfdcm_route: true        # PFDCM on a Route: the web UI's PACS page calls it from the browser
```

The web UI's PACS page talks to PFDCM **directly from your browser**, so without
`chris_pfdcm_route` that page cannot work. On OpenShift Local open
`https://chris-pfdcm.apps-crc.testing/docs` once and accept the certificate warning, as for the API.

Then run `site.yml` as usual. It finishes with a PACS test: it creates a small generated image in
Orthanc, queries for it through ChRIS, retrieves it, checks that the series arrived, and deletes it
again. Success ends with `ChRIS retrieved an image from the PACS.`

### 7.2 Try it by hand

1. **Add test images to Orthanc.** On OpenShift Local open `https://chris-orthanc.apps-crc.testing/ui/app/`
   (add `chris-orthanc.apps-crc.testing` to `/etc/hosts` as in step 4.5), click **Upload**, and drop in
   DICOM files. Use anonymised public data only, for example from
   [The Cancer Imaging Archive](https://www.cancerimagingarchive.net/).
2. **Query and retrieve in ChRIS.** Open the web UI, go to **PACS**, choose **ORTHANC**, search by
   patient ID, name or accession number, and click **Pull**.
3. The retrieved series appear under `SERVICES/PACS/ORTHANC` in the ChRIS file library, ready to
   use as input to plugins and pipelines.

Without a Route, reach Orthanc with a port-forward instead:

```shell
oc port-forward -n chris svc/chris-orthanc-dicom 8042:8042
# then open http://localhost:8042/ui/app/
```

### 7.3 Connect a real PACS

Add it to `chris_pacs_services`. The key is the name ChRIS shows:

```yaml
chris_pacs_services:
  HOSPITAL:
    info:
      aet: ChRIS             # ChRIS's AE title (chris_pacs_aet)
      aet_listener: ChRIS    # where the PACS sends images
      aec: HOSPITALPACS      # the PACS's own AE title
      serverIP: 10.1.2.3
      serverPort: "104"
```

The PACS administrator must also register ChRIS as a destination: AE title `ChRIS`, at an address
and port where oxidicom is reachable. **These playbooks do not expose oxidicom outside the cluster.**
You need a Service of type `LoadBalancer` or `NodePort` for `chris-oxidicom` (port 11111), a
NetworkPolicy exception that admits only the PACS's address, and firewall rules on both sides.
Agree these with your security team before connecting to a clinical PACS.

### 7.4 Notes

- Orthanc has **no login** here. Anyone who can reach its Route can read, change and delete images.
  Keep `chris_orthanc_route` off outside OpenShift Local, and never load real patient data into it.
- Orthanc's images live on their own volumes (`chris_orthanc_storage_size`, default 10 Gi). Turning
  `chris_orthanc_enabled` off later deletes them.
- PFDCM has **no login**, and its maintainers have noted that it passes request values to a shell
  (linked from [charts#45](https://github.com/HARBOR-Medical-AI/charts/issues/45)). With
  `chris_pfdcm_route`, anyone who can reach that address can query your PACS, pull studies into
  ChRIS, and possibly run commands in the PFDCM pod. Keep it off outside OpenShift Local until an
  authenticating proxy (for example OpenShift's OAuth proxy) sits in front of it.
- The playbook creates the PFDCM Route itself (`chris-pfdcm-ui`). The chart's `pfdcm.route` makes
  two Routes for one address, one of them to a Service that does not exist.

---

## 8. Day-to-day operations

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
| Logs of the PACS parts | `oc logs -n chris deploy/chris-chris-pfdcm`, `deploy/chris-oxidicom`, `deploy/chris-orthanc-dicom` |

`site.yml` is safe to run again: a second run changes nothing unless settings changed.

**Upgrading ChRIS:** change `chris_chart_version` and run `site.yml`. An upgrade migrates the
database, so back up first ([section 12](#12-before-you-put-patient-data-on-it)).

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

## 9. Configuration reference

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
| `chris_pfdcm_enabled` | `false` (`true` on OpenShift Local) | PFDCM and the oxidicom DICOM receiver |
| `chris_pfdcm_route` | `false` (`true` on OpenShift Local) | PFDCM Route, needed by the UI's PACS page |
| `chris_orthanc_enabled` | `false` (`true` on OpenShift Local) | Orthanc test PACS |
| `chris_orthanc_route` | `false` (`true` on OpenShift Local) | Web interface for Orthanc |
| `chris_pacs_services` | `{}` | PACS outside the cluster |
| `chris_pacs_smoke_test` | `true` | Retrieve a test image at the end, when Orthanc has a Route |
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

## 10. Troubleshooting

### 10.1 OpenShift Local

| Symptom | Fix |
|---|---|
| `bind: address already in use` on 6443, 80 or 443 | Another cluster or web server uses the port. Find it with `sudo ss -tanp \| grep -E ':(80\|443\|6443)'`, stop it, then `crc stop && crc start`. |
| `Unable to find a satisfying virtiofsd` | `sudo apt install virtiofsd`. Or `crc config set enable-shared-dirs false`, `crc delete`, `crc start`. |
| `crc: command not found` | `export PATH=$HOME/.local/bin:$PATH` |
| User not in `libvirt` group | Log out and back in after `crc setup`, then run it again. |
| Old `oc` gives odd errors | Run `eval $(crc oc-env)` to use the version that matches the cluster. |
| Downloads fail or hang | If you are behind a proxy or VPN, set `crc config set http-proxy` and `https-proxy`. |

### 10.2 Deployment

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

### 10.3 PACS

| Symptom | Fix |
|---|---|
| UI's PACS page calls `https://pfdcm.invalid` | Turn on `chris_pfdcm_route` and run `site.yml`. |
| UI's PACS page fails with a network or certificate error | Open `https://chris-pfdcm.<apps domain>/docs` in the browser once and accept the certificate. |
| ORTHANC missing from the PACS page | `oc logs -n chris deploy/chris-chris-pfdcm`; check that `chris_pfdcm_enabled` is on. |
| `500 Internal Server Error` on the PACS page | CUBE cannot reach PFDCM. If PACS was turned on after the first install with an older copy of these playbooks, CUBE still has the old address: `oc rollout restart deployment -n chris`. |
| The query fails | PFDCM cannot reach the PACS: check `serverIP`, `serverPort` and `aec`. |
| The query works but nothing arrives | Check Orthanc's jobs (`curl -k https://chris-orthanc.apps-crc.testing/jobs?expand`). A failed store job means the PACS cannot send to oxidicom: check its destination entry for AE title `ChRIS`. A successful one means oxidicom got the images: check that it has `OXIDICOM_QUEUE_NAME=pacs` (`oc set env -n chris deploy/chris-oxidicom --list`). oxidicom logs only warnings. |
| Orthanc pod in `CrashLoopBackOff` | Two Orthanc pods means a rolling restart is stuck: Orthanc locks its database. Run `site.yml`, which sets the `Recreate` strategy, or `oc patch deployment chris-orthanc-dicom -n chris --type merge -p '{"spec":{"strategy":{"type":"Recreate","rollingUpdate":null}}}'`. With one pod, check `oc logs -n chris deploy/chris-orthanc-dicom` and `oc get pvc -n chris`. |

### 10.4 Plugins

If the final test fails, or plugins don't run from the UI:

```shell
oc get pods,jobs -n chris
oc logs -n chris deploy/chris-pfcon --tail=50
oc get events -n chris --sort-by=.lastTimestamp | tail -20
```

---

## 11. Known issues in the upstream chart

The playbooks work around four bugs in `chris` chart 1.2.0. Remove the workarounds once fixed upstream.

1. **Duplicate environment variables.** The `create-incluster-cr` init container lists `PFCON_USER`
   and `PFCON_PASSWORD` twice. Helm 4's server-side apply rejects this, so the playbook passes
   `--server-side=false` when it finds Helm 4 (`roles/chris/tasks/backend.yml`).
2. **Wrong core plugin addresses.** The chart registers plugins 1, 2 and 3 from
   cube.chrisproject.org, which are now `pl-dymap`, `pl-shexec` and `pl-freesurfer`. The playbook
   overrides them with `pl-dircopy` (45), `pl-tsdircopy` (169) and `pl-topologicalcopy` (168).
   Deployments made before this fix also have those three unrelated plugins; they are harmless.
3. **PFDCM points at a non-existent Orthanc.** With Orthanc enabled, the chart names the PACS after
   the unset value `orthanc.config.dicomAet` and gives the address `<release>-orthanc-dicom`, which no
   Service has. The playbook sets that value and renames Orthanc to match
   (`roles/chris/templates/chris-values.yml.j2`). It also gives Orthanc volumes, without which it
   would try to write into its image, and the `Recreate` update strategy, without which a restart
   hangs because the new pod cannot open the database the old one holds.

4. **oxidicom sends registrations to a queue nobody reads.** oxidicom 3.1.0 queues PACS series
   for registration on `main2`, but CUBE 6.12.0 reads them from `pacs`. Images arrive and are
   stored, yet never appear in ChRIS. The playbook sets `OXIDICOM_QUEUE_NAME` to `pacs`
   (`chris_oxidicom_queue`).

Also note that the web UI chart is an alpha release, and PostgreSQL, RabbitMQ and NATS use
`bitnamilegacy` images pinned by the chart, which no longer receive updates.

## 12. Before you put patient data on it

- **OpenShift Local is for testing only.** Never put patient data on it.
- **Backups are not included.** Schedule `pg_dump` of the database and File Storage snapshots, and
  take both before upgrading.
- **NFS traffic is not encrypted** between the workers and the mount target.
- **PACS access needs a security review.** PFDCM has no login, so it stays inside the namespace.
  Exposing oxidicom to a clinical PACS needs a NetworkPolicy exception and firewall rules
  ([section 7.3](#73-connect-a-real-pacs)). Never use the Orthanc test PACS for real data.
- **Use an external, maintained database** for production instead of the `bitnamilegacy` image
  (`postgresql.enabled: false` and `postgresSecret` through `chris_extra_values`).
- Follow your organization's rules for PHI: access control, audit logging, encryption and network
  isolation of the cluster.

## 13. Repository layout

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
        ├── tasks/               preflight, namespace, storage, credentials, backend, ui, verify, smoke, pacs, absent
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
