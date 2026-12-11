
# Container image list for IBM Storage Scale container native

## IBM Storage Scale images acquired from nonentitled IBM Container Repository

The images that are listed in the following table are the container images that are obtained through the IBM Container Repository that do not require entitlement. These images can be anonymously pulled.

| Pod | Container | Repository | Image |
|-----|-----------|------------|---------------------|
| ibm-spectrum-scale-controller-manager-XXXXXXXXX-XXXXX | manager | icr.io/cpopen | ibm-spectrum-scale-operator@sha256:954676fcd3c053df6dd57d770a7ffdb9c1d0ad65af23c31173bdc43edc500c7b |
| ibm-spectrum-scale-csi-operator | operator | icr.io/cpopen  | ibm-spectrum-scale-csi-operator@sha256:d12087d94cac0e8907f2bd14bfd7e475ae32ac7a5d36e06a5f45745df05968e4 |
| must-gather-XXXXX | must-gather | icr.io/cpopen | ibm-spectrum-scale-must-gather@sha256:ef0e1ae2d8836763bead4ffbfc33ce72b26d0e84fb17ed4a1d42ccc0c82bb97a |

## IBM Storage Scale images that are acquired from entitled IBM Container Repository

The images that are listed in the following table are the container images that are obtained through entitlement to the IBM Container Repository.

| Pod | Container | Repository | Image |
|-----|-----------|------------|---------------------|
| workerX/masterX* | mmbuildgpl | cp.icr.io/cp/gpfs | ibm-spectrum-scale-core-init@sha256:3183cd5c07e33321572b01d33f9d96c8c156c7830f0671845ccd488966255f96 |
| workerX/masterX* | config | cp.icr.io/cp/gpfs | ibm-spectrum-scale-core-init@sha256:3183cd5c07e33321572b01d33f9d96c8c156c7830f0671845ccd488966255f96 |
| workerX/masterX* | gpfs (if using Data Access Edition) | cp.icr.io/cp/gpfs/data-access | ibm-spectrum-scale-daemon@sha256:8c018792d73e0f29979144f2acbb690c91ce28bac12209276a22cf8fddf557a8 |
| workerX/masterX* | gpfs (if using Data Management Edition) | cp.icr.io/cp/gpfs/data-management | ibm-spectrum-scale-daemon@sha256:e9d55c49aff3f601b5b7240fec1b8448b00fd73d5910279d9390368b0a5b46a7 |
| workerX/masterX* | logs | cp.icr.io/cp/gpfs | ibm-spectrum-scale-logs@sha256:a689634448e90ddc7dbdf4eb639b28f586cd92e5b61720bd84a7d3c3a71a56c9  |
| ibm-spectrum-scale-gui-X | liberty | cp.icr.io/cp/gpfs | ibm-spectrum-scale-gui@sha256:d9effe6078b6fb22af057349085d1c014831011b0c49e3c1d53b5eee2aeb9961 |
| ibm-spectrum-scale-gui-X | sysmon | cp.icr.io/cp/gpfs | ibm-spectrum-scale-monitor@sha256:9ce060bc2ef743caf428815e7a8a14bd5c448d409db03501841e66404496e8c8 |
| ibm-spectrum-scale-gui-X | postgres | cp.icr.io/cp/gpfs | postgres@sha256:996d0920e4ff9df1fc19dacb904492f3c1ec0ec1cc338f0ad7123be7731c5f5e |
| ibm-spectrum-scale-gui-X | logs | cp.icr.io/cp/gpfs | ibm-spectrum-scale-logs@sha256:a689634448e90ddc7dbdf4eb639b28f586cd92e5b61720bd84a7d3c3a71a56c9 |
| ibm-spectrum-scale-pmcollector-X | pmcollector | cp.icr.io/cp/gpfs | ibm-spectrum-scale-pmcollector@sha256:f65bc35cad0831e1e08d60feaae2e842749bc0c322cddca173ee4f2ac01c8fff |
| ibm-spectrum-scale-pmcollector-X | sysmon | cp.icr.io/cp/gpfs | ibm-spectrum-scale-monitor@sha256:9ce060bc2ef743caf428815e7a8a14bd5c448d409db03501841e66404496e8c8 |
| ibm-spectrum-scale-csi-snapshotter | csi-snapshotter | cp.icr.io/cp/gpfs/csi | csi-snapshotter@sha256:b03d3334f8035fa42660b166f6eb819a659a14774da020eb1b6c52cd422eaadb  |
| ibm-spectrum-scale-csi-attacher | ibm-spectrum-scale-csi-attacher | cp.icr.io/cp/gpfs/csi | csi-attacher@sha256:d1a26170efed45491074ca4545c81844eee2b9043fb885ac01fb4aed6f8b72d2 |
| ibm-spectrum-scale-csi-provisioner | csi-provisioner | cp.icr.io/cp/gpfs/csi | csi-provisioner@sha256:6ebe60fd8ed67a7f8a90d34402e9e706b274e53612d6fa5fbb8285728db622e2 |
| ibm-spectrum-scale-csi-driver-XXXXX | liveness-probe | cp.icr.io/cp/gpfs/csi | livenessprobe@sha256:19f2cf2f40e1987c7943945deca5f65cd4e4bf5cc0657fc78a5df131861578e8 |
| ibm-spectrum-scale-csi-driver-XXXXX | driver-registrar | cp.icr.io/cp/gpfs/csi | csi-node-driver-registrar@sha256:b7fefd08651f00ac4df1a196ed4c621c2451fbb899297fe9fad9e36c667af0c0 |
| ibm-spectrum-scale-csi-resizer-X | ibm-spectrum-scale-csi-resizer | cp.icr.io/cp/gpfs/csi | csi-resizer@sha256:48fb3deb93cd848e3c8998b6368f4322c93bb5ce4a90d1307b6dda0dbefb9a0e |
| ibm-spectrum-scale-csi-driver-XXXXX | ibm-spectrum-scale-csi | cp.icr.io/cp/gpfs/csi | ibm-spectrum-scale-csi-driver@sha256:5f9908abd4dbc0ce84f8e626ca473bc8a99895b26f355613e26716c02cf66f6d |
| ibm-spectrum-scale-grafana-bridge-X | grafanabridge | cp.icr.io/cp/gpfs | ibm-spectrum-scale-grafana-bridge@sha256:873e818830b3304dc2540eeac4981e702bb8a867601362409409b898e164d7b6 |
| coredns-XXXXX | coredns | cp.icr.io/cp/gpfs | ibm-spectrum-scale-coredns@sha256:c5a873bed0dde0556b77deb3fbb0ee5a364c1ecd1d4a94a471487da6814bce55 |

*Pod names that contain the mmbuildgpl, config, and gpfs containers may vary. The pod name is based on the shortname of the node that it was scheduled to.

>**NOTE:** This list is for information only.

## Air gapped

For air-gapped support, a production-grade Docker V2 registry that is available and accessible from the Red Hat OpenShift Container Platform cluster nodes is required. This might be such registry as Quay Enterprise, JFrog Artifactory, or Docker Registry. The Red Hat OpenShift Internal Registry is not supported.

When setting up your environment to be air-gapped, use `skopeo` to copy the following images from the IBM Entitled Container Registry to your internal production-grade image registry. For more information, see [Skopeo Copy to the Rescue](https://www.redhat.com/en/blog/skopeo-copy-rescue).

```bash
# IBM Storage Scale container native images
icr.io/cpopen/ibm-spectrum-scale-operator@sha256:954676fcd3c053df6dd57d770a7ffdb9c1d0ad65af23c31173bdc43edc500c7b
cp.icr.io/cp/gpfs/data-access/ibm-spectrum-scale-daemon@sha256:8c018792d73e0f29979144f2acbb690c91ce28bac12209276a22cf8fddf557a8
cp.icr.io/cp/gpfs/data-management/ibm-spectrum-scale-daemon@sha256:e9d55c49aff3f601b5b7240fec1b8448b00fd73d5910279d9390368b0a5b46a7
cp.icr.io/cp/gpfs/ibm-spectrum-scale-core-init@sha256:3183cd5c07e33321572b01d33f9d96c8c156c7830f0671845ccd488966255f96
cp.icr.io/cp/gpfs/ibm-spectrum-scale-coredns@sha256:c5a873bed0dde0556b77deb3fbb0ee5a364c1ecd1d4a94a471487da6814bce55
cp.icr.io/cp/gpfs/ibm-spectrum-scale-grafana-bridge@sha256:873e818830b3304dc2540eeac4981e702bb8a867601362409409b898e164d7b6
cp.icr.io/cp/gpfs/ibm-spectrum-scale-gui@sha256:d9effe6078b6fb22af057349085d1c014831011b0c49e3c1d53b5eee2aeb9961
cp.icr.io/cp/gpfs/ibm-spectrum-scale-logs@sha256:a689634448e90ddc7dbdf4eb639b28f586cd92e5b61720bd84a7d3c3a71a56c9
cp.icr.io/cp/gpfs/ibm-spectrum-scale-monitor@sha256:9ce060bc2ef743caf428815e7a8a14bd5c448d409db03501841e66404496e8c8
cp.icr.io/cp/gpfs/ibm-spectrum-scale-pmcollector@sha256:f65bc35cad0831e1e08d60feaae2e842749bc0c322cddca173ee4f2ac01c8fff
cp.icr.io/cp/gpfs/postgres@sha256:996d0920e4ff9df1fc19dacb904492f3c1ec0ec1cc338f0ad7123be7731c5f5e
icr.io/cpopen/ibm-spectrum-scale-must-gather@sha256:ef0e1ae2d8836763bead4ffbfc33ce72b26d0e84fb17ed4a1d42ccc0c82bb97a
# IBM Container Storage Interface (CSI) images
icr.io/cpopen/ibm-spectrum-scale-csi-operator@sha256:d12087d94cac0e8907f2bd14bfd7e475ae32ac7a5d36e06a5f45745df05968e4
cp.icr.io/cp/gpfs/csi/csi-attacher@sha256:d1a26170efed45491074ca4545c81844eee2b9043fb885ac01fb4aed6f8b72d2
cp.icr.io/cp/gpfs/csi/csi-node-driver-registrar@sha256:b7fefd08651f00ac4df1a196ed4c621c2451fbb899297fe9fad9e36c667af0c0
cp.icr.io/cp/gpfs/csi/csi-provisioner@sha256:6ebe60fd8ed67a7f8a90d34402e9e706b274e53612d6fa5fbb8285728db622e2
cp.icr.io/cp/gpfs/csi/csi-resizer@sha256:48fb3deb93cd848e3c8998b6368f4322c93bb5ce4a90d1307b6dda0dbefb9a0e
cp.icr.io/cp/gpfs/csi/csi-snapshotter@sha256:b03d3334f8035fa42660b166f6eb819a659a14774da020eb1b6c52cd422eaadb
cp.icr.io/cp/gpfs/csi/ibm-spectrum-scale-csi-driver@sha256:5f9908abd4dbc0ce84f8e626ca473bc8a99895b26f355613e26716c02cf66f6d
cp.icr.io/cp/gpfs/csi/livenessprobe@sha256:19f2cf2f40e1987c7943945deca5f65cd4e4bf5cc0657fc78a5df131861578e8
```
