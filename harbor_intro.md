Appliance running [Harbor](https://goharbor.io/) container image registry, based on Ubuntu 22.04. This appliance can be used to easily deploy a secure self-managed image repository. This appliance can be used in combination to OneKE or any other Kubernetes distribution. 

It comes with all the necessary software. When instantiating it, the configuration provided will be applied and Harbor will be run accordingly.

> [!IMPORTANT]
> This appliance is not prepared for reconfiguration, updating ``CONTEXT`` attributes once the service is deployed it has no effect.

# Release Notes

Details for each release are available on the [release page](https://github.com/OpenNebula/one-apps/releases), which provides comprehensive information for every version. The Harbor appliance is based  on Ubuntu 22.04 (for x86-64).

| Component                       | Version                                  |
|---------------------------------|------------------------------------------|
| Harbor                          | latest   [ 2.9.4 ]                       |

Next: [Harbor Quick Start](harbor_quick)