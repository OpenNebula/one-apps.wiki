# OpenNebula Apps Documentation

OpenNebula [appliances](https://docs.opennebula.io/stable/marketplace/appliances/overview.html) are Virtual Machines designed to provide specific functions or deploy various services in an OpenNebula cloud. They are distributed through the [OpenNebula Marketplace](https://marketplace.opennebula.io/) and pre-configured to run on any OpenNebula infrastructure.

The OneApps project gives you the possibility of easily building your own customized appliances, by providing the same tools used by OpenNebula to build them for the Marketplace. In the `one-apps` repository you will find:

* Contextualization packages for Linux and Windows operating systems. These packages facilitate seamless integration of VM guests with OpenNebula by configuring networking, user accounts and SSH keys; running customized startup scripts, and performing various other operations.
* Packer build scripts crafted to generate contextualized qcow2 disk images compatible with a variety of standard Linux OS distributions.
* The OneKE Kubernetes distribution, which greatly streamlines deployment of Kubernetes, ensuring a more efficient and optimized experience.
* The Virtual Router (VR) appliance, which delivers multiple virtualized network functions (VNFs) to enhance network operations in your cloud.
* Specialized appliances: the OpenNebula Wordpress appliance, the Harbor Container Registry, and the MiniIO S3 Appliance.

## Contents

* [OpenNebula Apps Overview](apps_intro)
* [OS Appliances Update Policy](apps_update_policy)
* [OneApps Quick Intro](general_quick_intro)
* Build Instructions
  * [Requirements](tool_reqs)
  * [Using the Build Tools](tool_use)
  * [Developer Information](tool_dev)
* Linux Contextualization Packages
  * [Release Notes](linux_release)
  * [Installation](linux_installation)
  * [Features and Usage](linux_feature)
  * [Context Attributes reference](linux_ref)
  * [Developer Information](linux_dev)
  * [Troubleshooting and Logs](linux_log)
* Windows Contextualization Packages
  * [Release Notes](win_release)
  * [Installation](win_installation)
  * [Features and Usage](win_feature)
  * [Context Attributes reference](win_ref)
  * [Developer Information](win_dev)
  * [Troubleshooting and Logs](win_log)
* OneKE (OpenNebula Kubernetes Edition)
  * [Overview & Release Notes](oneke_intro)
  * [Quick Start](oneke_quick)
  * [Architecture](oneke_architecture)
  * [Kubernetes Components](oneke_components)
    * [Persistent Storage](oneke_longhorn)
    * [Ingress Controller](oneke_traefik)
    * [Load Balancing](oneke_lb)
  * [Deploying OneKE](oneke_deploy)
  * [Operating OneKE](oneke_ops)
  * [OneKE Cloud Controller](oneke_cloud_controller)
  * [Troubleshooting](oneke_troubleshoot)
* Virtual Router
  * [Overview & Release Notes](vr_intro)
  * [Quick Start](vr_quick)
  * [OpenRC Services](vr_services)
  * Virtual Router Modules
    * [Router4](vr_router4)
    * [Router6](vr_router6)
    * [Management VRF](vr_mgmt_vrf)
    * [NAT4](vr_nat4)
    * [SDNAT4](vr_sdnat4)
    * [Load Balancing](vr_balancing)
    * [DNS](vr_dns)
    * [DHCP4](vr_dhcp4)
    * [Keepalived: Failover](vr_keepalive)
    * [Wireguard VPN](vr_wg)
    * [GRE Tunnels](vr_gre)
  * [Glossary](vr_glossary)
* WordPress
  * [Overview & Release Notes](wp_intro)
  * [Features and usage](wp_feature)
* Harbor Container Registry
  * [Overview & Release Notes](harbor_intro)
  * [Quick Start](harbor_quick)
  * [Features and usage](harbor_feature)
* MinIO
  * [Overview & Release Notes](minio_intro)
  * [Quick Start](minio_quick)
  * [Features and usage](minio_feature)
* vLLM AI
  * [Overview & Release Notes](vllm_intro)
  * [Quick Start](vllm_quick)
  * [Features and usage](vllm_feature)
* Slurm
  * [Overview & Release Notes](slurm_intro)
  * [Quick Start](slurm_quick)
  * [Features and usage](slurm_feature)
* NVIDIA Fabric Manager
  * [Overview & Release Notes](fabric_intro)
  * [Quick Start](fabric_quick)
  * [Features and usage](fabric_feature)
* NVIDIA NIM Service
  * [Overview & Release Notes](nim_intro)
  * [Quick Start](nim_quick)
  * [Features and usage](nim_feature)
* Rancher CAPI
  * [Overview & Release Notes](capi_intro)
  * [Quick Start](capi_quick)
  * [Features and usage](capi_feature)
* Development
  * [Virtual Router](vr_devel)
