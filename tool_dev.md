# Developer Information

## Repository Structure

```
├── appliances             # src for "service appliances", containing the appliance logic
│   ├── example            # example appliance implementation logic
│   ├── Harbor             # Harbor Docker Registry appliance
│   ├── lib                # Ruby libraries for appliance service management
│   ├── MinIO              # MinIO storage solution appliance logic
│   ├── OneKE              # OneKE service logic
│   ├── scripts
│   ├── VRouter            # VRouter logic
│   └── Wordpress          # Logic for the WordPress appliance from the OpenNebula Marketplace
├── build
├── context-linux          # src for Linux content packages
├── context-windows        # src for Windows context packages
├── export                 # where built images are dumped to
│   ├── alma8.qcow2
│   ├── alpine318.qcow2
└── packer                 # Packer build scripts for each distribution
    ├── alma
    ├── alpine
    ├── alt
    ├── amazon
    ├── build.sh
    ├── debian
    ├── devuan
    ├── fedora
    ├── freebsd
    ├── ol
    ├── opensuse
    ├── plugins.pkr.hcl
    ├── postprocess.sh     # Script used by every appliance to remove any ID acquired during the build process from the VM
    ├── rhel
    ├── rocky
    ├── service_example
    ├── service_Harbor
    ├── service_MinIO
    ├── service_OneKE
    ├── service_OneKEa -> service_OneKE/
    ├── service_VRouter
    ├── service_Wordpress
    └── ubuntu
```

## Appliance Build Process

Appliances are constructed using [Packer.io](https://www.packer.io/) templates, each tailored to accommodate the unique characteristics of various distributions. Within the [packer directory](https://github.com/OpenNebula/one-apps/tree/master/packer), individual folders for each distribution contain:

* A Packer template file
* Customization scripts (*.sh files)
* cloud-init.yaml user data (if required)

```
└── packer
    ├── alma
    │   ├── 10-upgrade-distro.sh
    │   ├── 11-update-grub.sh
    │   ├── 11-zzz.sh
    │   ├── 80-install-context.sh.8
    │   ├── 80-install-context.sh.9
    │   ├── 81-configure-ssh.sh
    │   ├── 98-collect-garbage.sh
    │   ├── alma.pkr.hcl                           # packer template
    │   ├── cloud-init.yml
    │   ├── plugins.pkr.hcl -> ../plugins.pkr.hcl
    │   └── variables.pkr.hcl
```


For multiple versions of the same distribution, like [Debian 10, 11, and 12](https://github.com/OpenNebula/one-apps/blob/master/packer/debian/debian.pkr.hcl), a shared Packer template is used, with the version passed to Packer as a parameter.

Whenever feasible, distributions with 'cloud' images serve as the starting point, launched via cloud-init within the Packer [Qemu Builder](https://developer.hashicorp.com/packer/integrations/hashicorp/qemu/latest/components/builder/qemu). In cases where 'cloud' images aren't available, the default image is used, and an installer is executed.

Primarily, this stage focuses on installing 'one-context' packages, alongside package updates and the removal of redundant elements.

Subsequently, [post-processing](https://github.com/OpenNebula/one-apps/blob/master/packer/postprocess.sh) takes place within Packer, involving the utilization of [virt-sysprep](https://www.libguestfs.org/virt-sysprep.1.html) and [virt-sparsify](https://www.libguestfs.org/virt-sparsify.1.html).

Lastly, the image undergoes compression using `qemu-img convert -c`. While image compression can be a Packer option, a separate final compression step often yields smaller image sizes.

## Create a new Appliance

In order to create a new appliance you'll need to

- Create your custom appliance logic within a directory at `./appliances`
  - We provide a set of bash and a ruby libraries to use the framework that handles the inteaction with `one-context` and streamlines the build process.
  - Define the logic for the install phase. This logic will be invoked when the `make <your_appliance_name>` command is executed.
  - Define the logic for the configure phase. This logic will be invoked when the appliance is instantiated as a VM by the OpenNebula frontend.
- Create a new set of packer scripts for the appliance
  - link your custom appliance logic on the packer entrypoint
  - source a base Linux distribution to extend from that as the base OS
- add a `Makefile` and `Makefile.cfg` entry linking those packer scripts

### Example Database as a Service use case

An example appliance exists at `./appliances/example`. It will create a qcow2 image that holds a **Database as a Service** type of workload using mariadb behind the scenes.

In order to build it, run `make service_example`. This will
- build the context packages if these are not already built
- build the alma8 Linux image if it is not already built. This appliance is based on AlmaLinux 8.
- build the `service_example.qcow2` image at `./export`
  - The appliance build logic for this step is defined at `./appliances/example/example.sh` within the function `service_install`
  - This script is sourced by packer at `./packer/service_example/example.pkr.hcl` using the following code
```hcl
  provisioner "file" {
    source      = "appliances/example/example.sh"
    destination = "/etc/one-appliance/service.d/appliance.sh"
  }
```

All of the source code mentioned in this example has plenty of comments showcasing why it is there. Refer to it for more details.

### Use the new appliance

In order to use it, you create a VM Template with the following contents

```
CONTEXT=[
  NETWORK="YES",
  ONEAPP_DB_NAME="mariadb_database",
  ONEAPP_DB_PASSWORD="mariadb_user_password",
  ONEAPP_DB_ROOT_PASSWORD="mariadb_root_password",
  ONEAPP_DB_USER="mariadb_user",
  SSH_PUBLIC_KEY="$USER[SSH_PUBLIC_KEY]" ]
CPU="1"
DISK=[
  IMAGE_ID="9" ]
GRAPHICS=[
  LISTEN="0.0.0.0",
  TYPE="vnc" ]
MEMORY="1024"
NIC=[
  NETWORK_ID="0" ]
OS=[
  ARCH="x86_64" ]
VCPU="2"
```

The important bit here is the following attributes in the CONTEXT section

```
  ONEAPP_DB_NAME="mariadb_database",
  ONEAPP_DB_PASSWORD="mariadb_user_password",
  ONEAPP_DB_ROOT_PASSWORD="mariadb_root_password",
  ONEAPP_DB_USER="mariadb_user",
```

These parameters dictate the database connection information. Then you instantiate the VM Template and you should get a VM with a mariadb server with a database that you can connect to. The logic for this process is defined at at `./appliances/example/example.sh` within the function `service_configure`.

You can also modify this VM Template and use the [User Inputs](https://docs.opennebula.io/stable/management_and_operations/vm_management/vm_templates.html#vm-guide-user-inputs) feature to create a Wizard experience for the end user when the VM is instantiated through both the Web Interface and the CLI.

