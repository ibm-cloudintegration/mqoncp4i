# mqoncp4i

Working directory for the **IBM MQ on Cloud Pak for Integration (CP4I) PoT** labs.

`MQ_setup.sh` takes a student number and namespace, then generates every deployment script, YAML and test script that student needs for the MQ labs from the `*_template` files.

## Repository layout

All lab content lives in [`MQonCP4I/`](MQonCP4I).

| Path | Purpose |
|------|---------|
| [`MQ_setup.sh`](MQonCP4I/MQ_setup.sh) | Entry point. Generates the build scripts for the StreamQ, Native HA / CRR and UniCluster labs. |
| [`set_properties.sh`](MQonCP4I/set_properties.sh) | Called by `MQ_setup.sh`. Picks the cluster URLs and renders `setup.properties` from the template. |
| [`setup.properties_template`](MQonCP4I/setup.properties_template) | MQ license/version, storage class, cluster logins. |
| [`0-generate-certificates.sh`](MQonCP4I/0-generate-certificates.sh) | Creates the CA and queue manager TLS certificates for Native HA / CRR (needs `openssl` and `keytool`). |
| [`Cleanup_cluster.sh`](MQonCP4I/Cleanup_cluster.sh) | Removes the Native HA / CRR resources for students 1-20 on both clusters (needs `kubeadmin` passwords). |
| [`template/`](MQonCP4I/template) | Script templates rendered by `MQ_setup.sh`. |
| [`gettingstarted/`](MQonCP4I/gettingstarted) | Getting started lab (`deploy/` and `test/`). |
| [`multiinstance/`](MQonCP4I/multiinstance) | Multi-instance queue manager lab. |
| [`streamq/`](MQonCP4I/streamq) | Streaming queues lab. |
| [`nativeha-crr/`](MQonCP4I/nativeha-crr) | Native HA and Cross Region Replication (CRR) labs. |
| [`unicluster/`](MQonCP4I/unicluster) | Uniform cluster lab (`test/` and `test1/` hold the client test scripts). |
| [`tls/`](MQonCP4I/tls) | Sample client key database and `generate-test-cert.sh` for a self-signed test certificate. |
| [`.bob/`](.bob) | IBM Bob configuration (modes, rules, skills, MCP servers). Not needed to run the labs. |

## Prerequisites

- A Linux or macOS shell with `bash`, `tput` and `envsubst` (from `gettext`). On Windows use WSL or Git Bash.
- The OpenShift CLI (`oc`) and access to the CP4I cluster(s).
- `openssl` and `keytool` (JDK) for the Native HA / CRR certificates.

## Setup

Run everything from inside the `MQonCP4I` directory.

1. **Set the cluster URLs** in [`set_properties.sh`](MQonCP4I/set_properties.sh). Replace the placeholders:
   - `OCP_CLUSTER1` for students 1-10 (`xxxx...`).
   - `OCP_CLUSTER1` for students 11 and above (`yyyy...`), only needed if you use a second primary cluster because there are more than 10 students.
   - `OCP_CLUSTER2` (`zzzz...`) is the recovery cluster used for CRR.

   URLs use the form `https://api.<cluster-id>.<domain>:6443`.

2. **Check the storage class** in [`setup.properties_template`](MQonCP4I/setup.properties_template). `ocs-storagecluster-ceph-rbd` is the default; an alternative is left commented out. Also confirm `IBM_MQ_LICENSE` and `IBM_MQ_VERSION`.

3. **Generate the student scripts:**

   ```
   Usage:
   ./MQ_setup.sh -i <student number> -n <student namespace>
   ```

   Example for student 2 in namespace `student2`:

   ```
   ./MQ_setup.sh -i 2 -n student2
   ```

   The student number is zero-filled to two digits (`2` becomes `02`) and the queue manager prefix becomes `mq02`. You are asked to confirm the namespace and number (`y/n`). Use `mq00` for the instructor.

   Sample output:

   ```
   Are these correct?  The instance number is zero filled for numbers 1-9. (Y/N)y
   ...
   [INFO] Build the deployment yamls and test scripts for streamQ labs.
   [INFO] StreamQ build yaml script is complete.
   ....
   [INFO] Build the deployment yamls and test scripts for navtiveHA CRR labs.
   [INFO] nativeHA CRR build yaml script is complete.
   ....
   [INFO] Build the deployment yamls and test scripts for unicluster labs.
   [INFO] unicluster build yaml scripts is complete.
   ```

   If the namespace is `cp4i-mq`, no namespace prefix is added to the queue manager instance names.

## What gets generated

| Lab | Generated files |
|-----|-----------------|
| StreamQ | `streamq/deploy/strm-install.sh` |
| Native HA / CRR | `nativeha-crr/deploy/1-live-deploy.sh`, `2-recovery-deploy.sh`, `3-live-enable-crr.sh`, `4-recovery-enable-crr.sh`, `5-switch-roles.sh`, `6-get-roles.sh`, `nativeha-crr/test/getMessage-CRR-setup.sh`, `sendMessage-CRR-setup.sh`, and TLS certificates in `nativeha-crr/deploy/certs/` |
| UniCluster | `unicluster/deploy/uni-install.sh` |
| All | `setup.properties` (cluster logins), written to `MQonCP4I/` |

These files are listed in [`.gitignore`](.gitignore) and are not committed. `setup.properties` contains cluster credentials; never commit it.

Each lab's `deploy/` directory has its own `install.sh` or generated install script and a `cleanup.sh`. Run those from inside the lab's `deploy/` directory.

## Notes

- Shell scripts and templates must keep LF line endings; [`.gitattributes`](.gitattributes) enforces this.
- Certificates and keys created by `0-generate-certificates.sh` and `tls/generate-test-cert.sh` are generated locally and are not stored in the repository.
- `setup.properties_template` ships the shared lab password for the PoT student accounts. Change it if you use these scripts outside a lab environment.
