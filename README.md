# Oracle VM VirtualBox Installation Guide

A step-by-step Standard Operating Procedure (SOP) for downloading,
installing, and verifying **Oracle VM VirtualBox** on Windows 10/11 and
Linux desktops.

## 1. Purpose

This SOP explains how to download and install Oracle VM VirtualBox on a
personal computer so that users can create and run virtual machines
(VMs).

## 2. Scope

-   **Windows:** Windows 10 and Windows 11 (64-bit).
-   **Linux:** Supported Linux distributions. Select the package that
    matches your distribution and system architecture.

> **Note:** Installation may require administrator privileges. Save your
> work before starting because network interfaces may briefly disconnect
> during installation.

## 3. Requirements

Before starting, make sure that:

-   Your PC meets the system requirements for the VirtualBox release.
-   You have administrator or sudo access.
-   Hardware virtualization (Intel VT-x or AMD-V) is enabled in
    BIOS/UEFI.
-   You have a stable internet connection.
-   You have enough free disk space for VirtualBox and the virtual
    machines you plan to create.

### 3.1 Minimum Host PC Requirements

The following are the minimum practical host PC resources for running one
Ubuntu Server 24.04 LTS virtual machine for basic Linux training.

| Hardware | Minimum Requirement |
|---|---:|
| Processor | 2 cores (64-bit) |
| RAM | 4 GB |
| Free disk space | 30 GB |
| Architecture | x86_64 (64-bit) |
| Hardware virtualization | Intel VT-x or AMD-V enabled in BIOS/UEFI |

> **Note:** These are practical minimum recommendations for this training
> environment, not the official minimum system requirements for VirtualBox.
> A PC with 4 GB RAM may run slowly while the VM is running. Close
> unnecessary applications to improve performance.

### 3.2 Ubuntu Server 24.04 LTS VM Configuration

Use the following allocation when creating the training virtual machine:

| Configuration | Recommended Allocation |
|---|---|
| VM name | Ubuntu-24.04-Server |
| Operating system | Ubuntu Server 24.04 LTS (64-bit) |
| CPU | 1–2 vCPUs |
| RAM | 2 GB (2048 MB) |
| Virtual disk | 20 GB |
| Disk format | VDI |
| Disk allocation | Dynamically allocated |
| Network adapter | NAT |

**Training topics:**

- Linux installation and basic commands.
- Filesystem navigation and file management.
- User and group management.
- File permissions and ownership.
- APT package management.
- SSH server installation and configuration.
- IP address and basic network configuration.
- Service management with systemd.
- Bash scripting basics.
- Process and resource monitoring.

> **Resource guidance:** Do not allocate all host CPU cores or physical
> memory to the VM. Leave sufficient resources for Windows or Linux on
> the host. Keep in mind that snapshots and additional VM files require
> extra disk space.

## 4. Download VirtualBox

### 4.1 Windows 10/11

Download the Windows installer using the link below:

**[Download VirtualBox 7.2.24 for
Windows](https://download.virtualbox.org/virtualbox/7.2.24/VirtualBox-7.2.24-175303-Win.exe)**

Installer file:

`VirtualBox-7.2.24-175303-Win.exe`

### 4.2 Linux

Open the official VirtualBox Linux downloads page:

**[VirtualBox for Linux -- Official
Downloads](https://www.virtualbox.org/wiki/Linux_Downloads)**

1.  Identify your Linux distribution (for example, Ubuntu, Debian,
    Fedora, or openSUSE).
2.  Select the package or repository instructions for your distribution.
3.  Follow the official instructions for your distribution and release.
4.  Install any required build tools or kernel modules if the installer
    requests them.

> **Important:** Do not install a package intended for a different Linux
> distribution or release.

### 4.3 Ubuntu Server 24.04 LTS ISO Download

Download the Ubuntu Server 24.04 LTS installation ISO from the official
Ubuntu website:

**[Download Ubuntu Server 24.04 LTS](https://ubuntu.com/download/server)**

You can also browse the official Ubuntu 24.04 release directory:

**[Ubuntu 24.04 LTS ISO files](https://releases.ubuntu.com/24.04/)**

- **Operating system:** Ubuntu Server 24.04 LTS
- **Architecture:** AMD64 (64-bit / x86_64)
- **File format:** ISO
- **Use:** Installation media for the VirtualBox training VM

> **Important:** Download the Ubuntu Server ISO (not the Ubuntu Desktop
> ISO). Use the official release directory to select the latest available
> Ubuntu 24.04 point-release ISO.

## 5. Install VirtualBox on Windows 10/11

1.  Open the folder where the installer was downloaded.
2.  Right-click `VirtualBox-7.2.24-175303-Win.exe` and select **Run as
    administrator**.
3.  If Windows displays a User Account Control prompt, select **Yes**.
4.  In the setup wizard, select **Next**.
5.  Review the installation features and destination folder. Keep the
    default settings unless your organization requires a different
    location.
6.  Select **Next**.
7.  If the installer warns that network interfaces will be temporarily
    reset, save your work and select **Yes** to continue.
8.  Select **Install**.
9.  If Windows asks whether to install Oracle device software, verify
    that the publisher is Oracle and select **Install**.
10. Wait for the installation to finish.
11. Select **Finish**. VirtualBox may open automatically.

### 5.1 Confirm the Windows installation

1.  Open the **Start** menu.
2.  Search for **Oracle VM VirtualBox**.
3.  Launch the application.
4.  Confirm that the VirtualBox Manager window opens without an
    installation error.

## 6. Install VirtualBox on Linux

Linux installation steps differ by distribution. Use the official Linux
downloads page in Section 4.2 and follow the instructions for your exact
distribution and release.

General procedure:

1.  Open the official Linux downloads page.
2.  Select your distribution and follow its package or repository
    instructions.
3.  Open a terminal if the instructions require command-line
    installation.
4.  Run the commands provided by Oracle for your distribution. Use
    `sudo` where required.
5.  If prompted, install the matching kernel headers/build tools and
    allow the VirtualBox kernel modules to build.
6.  Reboot if the official instructions or installer require it.
7.  Launch **VirtualBox** from your desktop application menu.

### 6.1 Confirm the Linux installation

Open a terminal and run:

``` bash
VBoxManage --version
```

The command should return the installed VirtualBox version. You can also
launch the graphical application from the desktop application menu.

If the application reports that kernel drivers are unavailable, consult
the official installation instructions for your distribution. Check that
the kernel headers match the running kernel and that Secure Boot policy
permits the required modules.

## 7. Post-installation checks

After installation, verify the following:

-   [ ] VirtualBox Manager opens successfully.
-   [ ] The installed version is displayed.
-   [ ] No installation or kernel-driver error is reported.
-   [ ] The PC has been restarted if required by the installer.
-   [ ] Hardware virtualization is enabled.

## 8. Create and Install Ubuntu Server 24.04 LTS in VirtualBox

Use the Ubuntu Server 24.04 LTS ISO downloaded in Section 4.3.

### 8.1 Create the virtual machine

1.  Open **Oracle VM VirtualBox Manager**.
2.  Select **New**.
3.  Enter the VM name: `Ubuntu-24.04-Server`.
4.  Set the ISO image to the downloaded Ubuntu Server 24.04 LTS ISO.
5.  Select **Linux** as the operating system type and **Ubuntu (64-bit)**
    as the version, if prompted.
6.  Allocate **1–2 vCPUs**. Use 1 vCPU on a low-resource PC and 2 vCPUs
    if the host has enough CPU capacity.
7.  Allocate **2 GB RAM (2048 MB)** for the training VM. On a 4 GB host,
    close other applications and expect limited performance.
8.  Create a virtual hard disk with the following settings:
    - Disk format: **VDI**
    - Storage allocation: **Dynamically allocated**
    - Virtual disk size: **20 GB**
9.  Review the settings and select **Finish**.

### 8.2 Configure the VM network

1.  Select the Ubuntu VM and open **Settings → Network**.
2.  Under **Adapter 1**, enable **Network Adapter**.
3.  Set **Attached to** as **NAT**.
4.  Select **OK** to save the settings.

NAT is suitable for basic internet access from the guest VM. Advanced
networking exercises, such as connecting to the VM from other devices,
may require a different adapter mode or port forwarding.

### 8.3 Install Ubuntu Server

1.  Select the VM and click **Start**.
2.  Follow the Ubuntu Server installer on screen.
3.  Select the language, keyboard layout, and network configuration.
4.  Use the guided storage option to install Ubuntu on the VM's virtual
    disk. Confirm that the target is the virtual disk, not a physical
    host disk.
5.  Configure the user account, hostname, and password.
6.  If offered, enable **Install OpenSSH server** if SSH practice is part
    of the training.
7.  Complete the installation and reboot the VM when prompted.
8.  If the installer asks you to remove installation media, eject the
    ISO from **Devices → Optical Drives** and press Enter to reboot.
9.  Log in using the account created during installation.

### 8.4 Verify Ubuntu installation

After logging in, run:

```bash
lsb_release -a
uname -r
free -h
df -h
ip -br address
```

Confirm that Ubuntu 24.04 LTS is installed and that the VM has working
network connectivity.

> **Resource guidance:** The minimum host recommendation in this SOP is
> 4 GB RAM and 30 GB free disk space. Running a 2 GB VM on a 4 GB host
> leaves limited memory for Windows or Linux. Close unnecessary host
> applications and do not run multiple VMs at the same time. A host with
> more RAM will provide a smoother experience.

## 9. Troubleshooting

  -----------------------------------------------------------------------
  Issue                               Suggested action
  ----------------------------------- -----------------------------------
  Virtualization is disabled          Enable Intel VT-x or AMD-V in
                                      BIOS/UEFI.

  Windows installation is blocked     Run the installer as administrator
                                      and follow your organization's
                                      software-installation policy.

  Windows networking disconnects      This can occur while VirtualBox
  during setup                        network components are installed.
                                      Save work before installation and
                                      reconnect if needed.

  VM fails to start on Windows        Check whether Hyper-V, Windows
                                      Hypervisor Platform, or other
                                      virtualization/security features
                                      are affecting VirtualBox operation.
                                      Review the error message and
                                      current VirtualBox documentation
                                      before changing Windows features.

  Linux kernel driver is unavailable  Follow Oracle's instructions for
                                      the distribution; check kernel
                                      headers, build tools, module build
                                      status, and Secure Boot
                                      requirements.

  VM has no network access            Check the VM's **Settings →
                                      Network** configuration and confirm
                                      the selected adapter mode is
                                      suitable.
  -----------------------------------------------------------------------

## 10. Official resources

-   [Ubuntu Server 24.04 LTS download](https://ubuntu.com/download/server)

-   [VirtualBox 7.2.24 Windows
    installer](https://download.virtualbox.org/virtualbox/7.2.24/VirtualBox-7.2.24-175303-Win.exe)
-   [VirtualBox Linux
    downloads](https://www.virtualbox.org/wiki/Linux_Downloads)
-   [VirtualBox official website](https://www.virtualbox.org/)
-   [VirtualBox User Manual](https://www.virtualbox.org/manual/)

## 11. Version and document information

  Item                                      Details
  ----------------------------------------- --------------------------
  Software                                  Oracle VM VirtualBox
  Windows installer version                 7.2.24
  Supported Windows platforms in this SOP   Windows 10/11 (64-bit)
  Document                                  Installation SOP
  Format                                    Markdown (GitHub README)

------------------------------------------------------------------------

## Document Ownership

**Prepared By:** [Soiket](https://www.linkedin.com/in/soiket/ "LinkedIn Profile")  
**Document:** Oracle VM VirtualBox Installation SOP  
**Purpose:** Windows 10/11 and Linux Installation Guide

---

**End of SOP**
