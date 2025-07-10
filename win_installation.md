# Installing the Windows Context Packages

Download the MSI package into `C:\`:

```
https://github.com/OpenNebula/one-apps/releases/download/v7.0.0/one-context-7.0.0-0.msi
```

Or execute this command in PowerShell:

```
(New-Object Net.WebClient).DownloadFile("https://github.com/OpenNebula/one-apps/releases/download/v7.0.0/one-context-7.0.0-0.msi", "C:\one-context-7.0.0.msi")
```

The Windows Guest VMs require the OpenSSH server to run. To install the server:

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```
# Building Windows Images with Packer

Creating Windows images using Packer enables consistent and automated image creation. This guide outlines the steps to prepare the environment and build the images locally.

## Environment Setup

### 1. **Download the Windows ISO**
Acquire the installation ISO for the desired Windows version:
- **Windows 10/11 Home**: Download from the official [Microsoft website](https://www.microsoft.com/en-us/software-download/windows11).
- **Windows Server**: Download evaluation versions from the [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2022) for testing and non-production use.

Save the ISO file in the `iso` directory.

---

### 2. **Update the Variables File**
After downloading the ISO:
1. Open the `variables.auto.pkrvars.hcl` file.
2. Update the following fields with the ISO details:
   - **`iso_url`**: Path to the downloaded ISO file.
   - **`iso_checksum`**: SHA256 checksum of the ISO.

---

### 3. **Download VirtIO Drivers**
Next, obtain the VirtIO drivers for creating Windows images:
- Download the stable virtio-win ISO from the [VirtIO GitHub repository](https://github.com/virtio-win/virtio-win-pkg-scripts/blob/master/README.md).
- Place the drivers in the `iso` directory (ensure that the file is renamed to `virtio-win.iso`, as the Packer script expects this specific filename).

---

### 4. **Generate Windows Context Packages**
Prepare necessary context files for Windows images:
```bash
make context-windows
```

## Image Creation Process

Windows images can be created using the `make` command. For example, to create a Windows 10 Home image, run the following command:

```shell
sudo make windows10Home
```
By default, the **Administrator** account used throughout the build process is disabled after the setup is complete. If you wish to enable the **Administrator** account, you can use the `disable_administrator` variable, which is defined in the `variables.pkr.hcl` file. If you can't log into your VM after the setup completes, you can define a new user, password and SSH access with the [context features](win_feature#user-credentials).

You can monitor the entire build process in real time by connecting to a VNC session. During the build, Packer will provide an IP:PORT address in the logs. Use this address to connect to the VNC server and observe the Windows installation progress as it happens.

Once the build completes, the resulting Windows image will be saved in the export directory.
