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

## 8. Create a test virtual machine (optional)

To confirm that VirtualBox can start a VM:

1.  Open VirtualBox Manager.
2.  Select **New**.
3.  Enter a name for the test VM.
4.  Select the operating system type and version.
5.  Assign memory and virtual disk capacity appropriate for your PC and
    guest OS.
6.  Complete the wizard.
7.  Attach installation media (ISO) for an operating system you are
    authorized to install.
8.  Start the VM and follow the guest operating system's installation
    steps.

> **Resource guidance:** Do not allocate all host CPU cores or physical
> memory to a VM. Leave enough resources for the host operating system
> and other applications.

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

---

## Document Ownership

**Prepared By:** [Mynul Islam Soiket](https://www.linkedin.com/in/soiket/ "LinkedIn Profile")

**Document:** Oracle VM VirtualBox Installation SOP

**Purpose:** Windows 10/11 and Linux Installation Guide

---
---
