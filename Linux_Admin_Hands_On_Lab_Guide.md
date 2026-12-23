# Linux System Administration: Hands-On Lab Guide

**Duration:** 2 hours  **Level:** Beginner  **Systems:** Ubuntu Server 24.04 and Rocky Linux 9

## How to use this guide

- Modules follow the presentation slides in order.
- Type one command at a time and read the output.
- `$` prompts are not shown, so you can copy commands as they are.
- Replace `yourname` with your own username.
- Practise only on the lab VMs.

| Lab VM | IP address | SSH from laptop |
|---|---|---|
| ubuntu-lab | 10.0.2.10 | `ssh -p 2210 yourname@127.0.0.1` |
| rocky-lab | 10.0.2.11 | `ssh -p 2211 yourname@127.0.0.1` |

---

## Module 1: Set up your lab (Slide 3, before class)

### Step 1: Download
1. Oracle VirtualBox from virtualbox.org
2. Ubuntu Server 24.04 LTS ISO
3. Rocky Linux 9 Minimal ISO

### Step 2: Create two VMs
In VirtualBox click **New**. Give each VM:

| Setting | Value |
|---|---|
| Names | `ubuntu-lab`, `rocky-lab` |
| CPU | 2 |
| Memory | 2048 MB |
| Disk | 20 GB |

If VirtualBox offers **unattended installation**, skip it so you can see each step.

### Step 3: Install
- **Ubuntu:** create your user and tick **Install OpenSSH server**.
- **Rocky:** choose the disk, create your user and tick **Make this user administrator**.

**Check:** you can log in to both VMs.

---

## Module 2: VirtualBox network (Slide 4)

### Step 1: Create a NAT Network
**Tools > Network > NAT Networks > Create**
- Name: `LabNet`
- IPv4 prefix: `10.0.2.0/24`
- DHCP: enabled

### Step 2: Connect both VMs
**VM Settings > Network > Adapter 1 > Attached to: NAT Network > LabNet**

### Step 3: Add port forwarding in LabNet

| Name | Protocol | Host IP | Host port | Guest IP | Guest port |
|---|---|---|---|---|---|
| ubuntu | TCP | 127.0.0.1 | 2210 | 10.0.2.10 | 22 |
| rocky | TCP | 127.0.0.1 | 2211 | 10.0.2.11 | 22 |

Port forwarding starts working after you set the static IPs below.

---

## Module 3: Check the current network (Slide 5)

Run on both VMs:

```bash
ip addr                 # IP address and interface name
ip route                # gateway
cat /etc/resolv.conf    # DNS server
```

Write down your interface name. It is usually `enp0s3`. If yours is different, use your name in the next modules.

---

## Module 4: Ubuntu 24 static IP with Netplan (Slide 6)

Use the VirtualBox console, not SSH.

### Step 1: Find and back up the file
```bash
ls /etc/netplan/
sudo cp /etc/netplan/50-cloud-init.yaml ~/netplan.bak
```

### Step 2: Edit it
```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Replace the content with:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 10.0.2.10/24
      routes:
        - to: default
          via: 10.0.2.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

Use spaces, never Tab. Save with `Ctrl+O`, `Enter`, then exit with `Ctrl+X`.

### Step 3: Apply
```bash
sudo chmod 600 /etc/netplan/50-cloud-init.yaml
sudo netplan try        # press Enter to keep the change
sudo netplan apply
ip addr show enp0s3
```

**Check:** you see `10.0.2.10/24`.

**Undo if needed:**
```bash
sudo cp ~/netplan.bak /etc/netplan/50-cloud-init.yaml
sudo netplan apply
```

---

## Module 5: Rocky 9 static IP with sysconfig (Slide 7)

Use the VirtualBox console, not SSH. Rocky does not use Netplan. The `ifcfg` files are deprecated in Rocky 9 and do not work in Rocky 10.

### Step 1: Move the old profile away
```bash
ls /etc/NetworkManager/system-connections/
sudo mv /etc/NetworkManager/system-connections/enp0s3.nmconnection /root/
```

### Step 2: Create the ifcfg file
```bash
sudo vi /etc/sysconfig/network-scripts/ifcfg-enp0s3
```

Press `i`, type the content below, press `Esc`, then type `:wq` and press `Enter`.

```ini
TYPE=Ethernet
NAME=enp0s3
DEVICE=enp0s3
ONBOOT=yes
BOOTPROTO=none
IPADDR=10.0.2.11
PREFIX=24
GATEWAY=10.0.2.1
DNS1=8.8.8.8
```

### Step 3: Apply
```bash
sudo nmcli connection reload
sudo nmcli connection up enp0s3
ip addr show enp0s3
```

**Check:** you see `10.0.2.11/24`.

**Undo if needed:**
```bash
sudo rm /etc/sysconfig/network-scripts/ifcfg-enp0s3
sudo mv /root/enp0s3.nmconnection /etc/NetworkManager/system-connections/
sudo nmcli connection reload
sudo nmcli connection up enp0s3
```

---

## Module 6: Test and connect (Slide 8)

### Step 1: Test from each VM
```bash
ping -c 3 10.0.2.1       # gateway
ping -c 3 8.8.8.8        # internet
ping -c 3 google.com     # DNS
```

### Step 2: Test VM to VM (from Ubuntu)
```bash
ping -c 3 10.0.2.11
```

### Step 3: SSH from your laptop (PowerShell or Terminal)
```bash
ssh -p 2210 yourname@127.0.0.1    # Ubuntu
ssh -p 2211 yourname@127.0.0.1    # Rocky
```

Type `yes` for the first connection. Type `exit` to leave.

---

## Module 7: What is Linux and folders (Slides 9 and 10)

```bash
cat /etc/os-release     # which Linux is this?
uname -r                # kernel version
echo $SHELL             # which shell
ls /                    # top folders
cd /etc
pwd
ls /var/log
cd ~
```

---

## Module 8: First commands and files (Slides 11 and 12)

Rocky Minimal may not have `nano`. Install it first:
```bash
sudo dnf install -y nano
```

### Step 1: Look around
```bash
whoami
pwd
ls -l
man ls        # press q to quit
clear
```

### Step 2: Work with files
```bash
mkdir practice
cd practice
touch notes.txt
nano notes.txt          # type a line, save, exit
cat notes.txt
cp notes.txt copy.txt
mv copy.txt old.txt
rm old.txt              # there is no undo
ls
cd ~
```

**Check:** `ls practice` shows only `notes.txt`.

---

## Module 9: Users and sudo (Slide 13)

```bash
sudo useradd -m -s /bin/bash amin
sudo passwd amin
id amin
```

Give admin rights (run the line for your system):
```bash
sudo usermod -aG sudo amin     # Ubuntu
sudo usermod -aG wheel amin    # Rocky
```

Test the new user:
```bash
su - amin
sudo whoami      # answer: root
exit
```

Remove the user:
```bash
sudo userdel -r amin
```

---

## Module 10: File permissions (Slide 14)

`r = 4`, `w = 2`, `x = 1`

### Step 1: Create a script
```bash
cd ~/practice
nano hello.sh
```

```bash
#!/bin/bash
echo "Hello $(whoami)"
echo "Today is $(date)"
```

### Step 2: Change the permission and run it
```bash
ls -l hello.sh
./hello.sh             # Permission denied
chmod 755 hello.sh
ls -l hello.sh
./hello.sh             # works
```

### Step 3: Make a private file
```bash
chmod 600 notes.txt
ls -l notes.txt        # -rw-------
cd ~
```

---

## Module 11: Install software (Slide 15)

**Ubuntu**
```bash
sudo apt update
sudo apt upgrade -y
apt search tree
sudo apt install -y tree
tree ~
sudo apt remove -y tree
```

**Rocky**
```bash
sudo dnf update -y
dnf search tree
sudo dnf install -y tree
tree ~
sudo dnf remove -y tree
```

In class, the upgrade can take several minutes. Do it before class if possible.

```bash
top        # press q to quit
```

---

## Module 12: Manage services (Slide 16)

The SSH service is `ssh` on Ubuntu and `sshd` on Rocky.

```bash
systemctl status ssh       # Ubuntu
systemctl status sshd      # Rocky
```

On Ubuntu 24, `ssh` can show as inactive until the first connection. This is normal.

Practise start, stop, enable and logs in the next module with `nginx`.

---

## Module 13: Your first web server (Slide 17)

### Step 1: Install and start
**Ubuntu**
```bash
sudo apt install -y nginx
sudo systemctl enable --now nginx
```

**Rocky**
```bash
sudo dnf install -y nginx
sudo systemctl enable --now nginx
```

### Step 2: Check
```bash
systemctl status nginx      # press q to quit
curl http://localhost
```

### Step 3: Stop and start again
```bash
sudo systemctl stop nginx
curl http://localhost       # fails
sudo systemctl start nginx
curl http://localhost       # works
sudo journalctl -u nginx -n 20
```

### Step 4: Bonus, open Rocky from Ubuntu
On Rocky:
```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```
On Ubuntu:
```bash
curl http://10.0.2.11
```

---

## Module 14: Review (Slide 18)

1. Which tool sets the network on Ubuntu 24?
2. Where is the Rocky ifcfg file?
3. `ping 8.8.8.8` works but `google.com` fails. Why?
4. What does `644` mean?
5. What is the difference between `start` and `enable`?

<details>
<summary>Answers</summary>

1. Netplan
2. `/etc/sysconfig/network-scripts/`
3. DNS problem
4. Owner can read and write; group and others can only read
5. `start` runs it now; `enable` starts it at every boot

</details>

---

## Quick troubleshooting

| Problem | What to check |
|---|---|
| 64-bit VM will not start | Enable virtualization in BIOS |
| No IP address | `ip addr`, VM adapter attached to LabNet |
| Cannot ping gateway | IP address and prefix |
| Cannot ping 8.8.8.8 | Gateway line |
| Cannot ping google.com | DNS line |
| Netplan error | Spaces and indentation |
| SSH from laptop fails | Static IP, port forwarding rule, SSH service |
| Service will not start | `sudo journalctl -xeu nginx` |
