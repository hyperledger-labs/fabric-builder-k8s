# Installation

Installing the k8s builder is part of the process of creating a production Fabric peer.

For more information, see the [Checklist for a production peer](https://hyperledger-fabric.readthedocs.io/en/latest/deploypeer/peerchecklist.html#chaincode-externalbuilders) Fabric documentation.

## Sample peer image

A sample [k8s-fabric-peer image](https://github.com/hyperledger-labs/fabric-builder-k8s/pkgs/container/fabric-builder-k8s%2Fk8s-fabric-peer) is available. The `k8s-fabric-peer` is based on the Hyperledger sample [fabric-peer](https://github.com/hyperledger/fabric/pkgs/container/fabric-peer) with the k8s builder preconfigured.

You can build your own sample `k8s-fabric-peer` image using using the provided [Dockerfile](https://github.com/hyperledger-labs/fabric-builder-k8s/blob/main/Dockerfile) with the `HLF_IMAGE` and `HLF_IMAGE_DIGEST` arguments to specify a different container registry, or your own base peer image.

```shell
docker build -t k8s-fabric-peer --build-arg HLF_IMAGE=ghcr.io/hyperledger/fabric-peer --build-arg HLF_IMAGE_DIGEST=sha256:3e25adc31a757ee19dd8a24afdc9ac5aa46a86b3cb56fc93068b0e594706d6aa .
```

## Prebuilt binaries

Prebuilt binaries are available to download from the [releases page](https://github.com/hyperledger-labs/fabric-builder-k8s/releases).

## Install from source

To install from source in `/opt/hyperledger/k8s_builder`, use the `go install` command.

```shell
mkdir -p /opt/hyperledger/k8s_builder/bin
cd /opt/hyperledger/k8s_builder/bin
GOBIN="${PWD}" go install github.com/hyperledger-labs/fabric-builder-k8s/cmd/...@v0.13.0
```
