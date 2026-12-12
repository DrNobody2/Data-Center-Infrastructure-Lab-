# Project 01 - Enterprise Server Commissioning

December 2026

For my first infrastructure project, I decided to bring an old Dell PowerEdge SC1435 back into operation. The server dates back to around 2006, so it's certainly not cutting-edge technology, but it still provides a good opportunity to work with physical enterprise hardware.

I wanted to establish a separate network, remotely administer the server, inspect its hardware, and identify any existing reliability issues without interfering with my household network.

## Equipment

| Component | Specifications |
| --- | --- |
| Server | Dell PowerEdge SC1435 |
| BIOS | 1.1.2 |
| Processors | 2 × AMD Opteron 2212 @ 2.00 GHz |
| Cores / Threads | 4 / 4 |
| RAM | Approximately 1 GB |
| Storage | 2 × 149 GiB SATA HDDs |
| Operating System | Debian 13.4 (Trixie) |
| Kernel | 6.12.73+deb13-amd64 |
| Network Switch | Cisco SG102-24 |
| Workstation | Windows PC |

## 1. Getting the Server Running

I started by connecting a monitor and keyboard to the server and entering the BIOS to inspect the hardware.

The server already had Debian installed from a previous setup. Unfortunately, I had forgotten the login credentials. Apparently, my past self wasn't particularly concerned about future accessibility.

I recovered access through the GRUB recovery environment and reset the account password without reinstalling Debian.

After logging in, I used the following commands to inspect the system:

| Command | Purpose |
| --- | --- |
| `lscpu` | Processor information |
| `free -h` | Memory usage |
| `lsblk` | Storage devices and partitions |
| `cat /etc/os-release` | Operating system information |
| `uname -r` | Kernel version |
| `systemctl --failed` | Failed system services |
| `uptime` | System uptime and load |
| `systemctl status ssh` | SSH service information |

No failed system services were reported, and OpenSSH was already installed, enabled, and running.

## 2. Building the Network

I connected my Windows workstation and Debian server to a Cisco SG102-24 switch using Ethernet cables.

Since the switch is unmanaged, no switch configuration was required. I kept it disconnected from my household router. Taking down the family's internet was not part of the project.

```mermaid
graph TD
    S["Cisco SG102-24"]
    D["Dell PowerEdge SC1435<br/>10.10.10.10/24"]
    W["Windows Workstation<br/>10.10.10.30/24"]
    D ---|Ethernet| S
    W ---|Ethernet| S
```

| Device | Interface | IPv4 Address |
| --- | --- | --- |
| Debian Server | enp1s0 | 10.10.10.10/24 |
| Windows Workstation | Ethernet | 10.10.10.30/24 |

The Windows workstation initially assigned itself a 169.254.x.x address because there was no DHCP server available on the isolated network.

I manually assigned static IPv4 addresses to both devices within the 10.10.10.0/24 subnet.

After configuring both devices, I successfully established communication using ICMP and connected to the server through SSH.

This allowed me to administer the server directly from my Windows workstation without needing its monitor or keyboard.

## 3. Making the Network Configuration Permanent

The initial IP address assigned to the Debian server was temporary and would disappear after a reboot.

Before making any changes, I inspected the existing network configuration using:

```bash
cat /etc/network/interfaces
systemctl is-active networking NetworkManager systemd-networkd
nmcli device status
nmcli connection show
```

Both networking and NetworkManager were active, while systemd-networkd was inactive.

I created a NetworkManager connection profile named `lab-static` with the following settings:

| Setting | Configuration |
| --- | --- |
| Interface | enp1s0 |
| IPv4 Address | 10.10.10.10/24 |
| IPv4 Method | Manual |
| Default Gateway | None |
| Automatic Connection | Enabled |
| Connection Priority | 100 |
| IPv6 | Disabled for this profile |

After activating the profile, I rebooted the server and successfully reconnected through SSH without manually assigning the IP address again.

The configuration now persists across system restarts.

## 4. Installing Software Without Internet Access

I wanted to inspect the condition of both physical hard drives using SMART diagnostics. However, smartmontools was not installed on the server.

Since the server had no internet connection, I downloaded the Debian package on my Windows workstation and transferred it using SCP.

I then installed the package locally using `dpkg`.

My first installation attempt failed because I specified a relative path instead of an absolute path. Adding the missing forward slash before `tmp` resolved the issue.

```bash
dpkg -i /tmp/smartmontools_7.4-3_amd64.deb
smartctl --version
```

Smartmontools 7.4 was successfully installed and verified without connecting the server to the internet.

## 5. Inspecting the Hard Drives

The server contained two mechanical SATA hard drives.

| Device | Manufacturer | Model | Capacity |
| --- | --- | --- | --- |
| /dev/sda | Seagate | ST3160812AS | 149 GiB |
| /dev/sdb | Western Digital | WD1602ABKS-18N8A0 | 149 GiB |

I used the following commands to inspect their condition:

```bash
smartctl -H -A /dev/sda
smartctl -H -A /dev/sdb
smartctl -l error /dev/sda
smartctl -l error /dev/sdb
smartctl -l selftest /dev/sda
smartctl -l selftest /dev/sdb
```

Both drives initially reported a passing SMART health assessment. However, the individual diagnostic attributes told a different story.

### Diagnostic Results

| Attribute | Seagate | Western Digital |
| --- | ---: | ---: |
| Overall SMART Health | PASSED | PASSED |
| Power-on Hours | 105,058 | 90,852 |
| Reallocated Sectors | 159 | 0 |
| Pending Sectors | 2 | 0 |
| Uncorrectable Sectors | 2 | 0 |
| ATA Errors | 11,162 | 0 |
| Temperature | 31°C | 26°C |

Between the two drives, there were more than 195,000 recorded operating hours. Retirement apparently was never an option.

### The Degraded Seagate Drive

Despite passing its overall SMART assessment, the Seagate drive showed several signs of degradation:

- 159 reallocated sectors.
- 2 pending sectors.
- 2 offline uncorrectable sectors.
- 11,162 recorded ATA errors.

The error log also showed repeated uncorrectable read errors at logical block address 1245217, along with another error at address 8760474.

These findings demonstrated why an overall SMART pass should not be treated as proof that a drive is reliable.

I determined that the Seagate drive should not be trusted with important data. Replacement is recommended, with any necessary data recovery or backup performed beforehand.

I did not format, repair, or replace the drive during this project.

### The Western Digital Drive

The Western Digital drive contains the Debian installation. It reported no reallocated, pending, or uncorrectable sectors and had no recorded ATA errors.

I performed a short SMART self-test:

```bash
smartctl -t short /dev/sdb
```

During the process, the diagnostic output initially indicated an interrupted test or a test already in progress.

Rather than immediately forcing another test, I checked its execution status using:

```bash
smartctl -c /dev/sdb
```

The output confirmed that the test was progressing.

After completion, I retrieved the results using:

```bash
smartctl -l selftest /dev/sdb
```

The test completed without error, with no failing logical block address reported.

Although the drive passed the short diagnostic, its extensive operating history makes regular backups and eventual replacement important.

## 6. Final Results

| Task | Result |
| --- | --- |
| Server boot and hardware inspection | Successful |
| Linux account recovery | Successful |
| System service inspection | No failed units reported |
| Physical network deployment | Successful |
| Static IPv4 configuration | Successful |
| ICMP connectivity | Successful |
| SSH remote administration | Successful |
| Network persistence after reboot | Verified |
| Offline software installation | Successful |
| Physical disk diagnostics | Completed |
| Degraded storage identification | Replacement recommended |

## What I Learned

This project gave me practical experience working with physical server hardware, Linux administration, network configuration, remote access, offline software installation, and storage diagnostics.

The most interesting part was discovering that a drive could report a passing SMART assessment while still showing substantial evidence of degradation.

It reinforced the importance of investigating individual diagnostic results rather than relying entirely on an automated health indicator.

The server is now accessible remotely through a persistent, isolated network and can be used for future infrastructure projects.

The Seagate drive replacement remains outstanding. No RAID configuration, managed VLAN deployment, or full-surface disk testing was performed during this project.
