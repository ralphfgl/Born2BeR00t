*This activity has been created as part of the 42 curriculum by rfeghali.*

# Born2beroot

## Description

Born2beroot is a system administration project from the 42 curriculum. The goal is to learn the fundamentals of Linux server administration by installing and configuring a secure virtual machine from scratch.

For this project, I chose **Debian** as the operating system. The virtual machine was configured following the project's security requirements, including encrypted partitions, user and password policies, firewall configuration, SSH access, and sudo rules.

The project provides practical experience with Linux, virtualization, security hardening, networking, and system management.

---

# Project Description

## Why I chose Debian

I chose **Debian** because it is known for its stability, reliability, and extensive documentation. It is widely used on servers and has a large community, making it easier to troubleshoot problems and learn Linux administration.

### Advantages
- Very stable and reliable
- Large software repositories
- Excellent documentation
- Lightweight installation

### Disadvantages
- Packages are sometimes older than in other distributions
- Less enterprise-focused than Rocky Linux
- Some configurations require more manual work

---

## Main Design Choices

### Disk Partitioning

The disk was partitioned using **LVM (Logical Volume Manager)** with encrypted storage.

Benefits:
- Easier disk management
- Ability to resize logical volumes
- Better organization of the filesystem
- Added security through disk encryption

Typical partitions include:
- `/`
- `/home`
- `/var`
- `/tmp`
- `/srv`
- `/var/log`
- `/var/log/audit`
- `swap`

---

### Security Policies

The system was configured following the project requirements:

- Encrypted partitions
- Strong password policy
- Password expiration
- Password complexity
- Limited sudo permissions
- SSH restricted to a custom port
- Root login disabled through SSH
- Firewall enabled
- Regular system updates

---

### User Management

Users were managed according to the project specifications:

- Created a non-root user
- Added the user to the `sudo` group
- Password aging configured
- Password complexity enforced using PAM

---

### Installed Services

The following services were installed:

- OpenSSH
- UFW firewall
- sudo
- cron
- monitoring script (wall broadcast)
- curl to for parrot banner

---

# Comparisons

## Debian vs Rocky Linux

| Debian | Rocky Linux |
|---------|-------------|
| Community distribution | Enterprise-oriented distribution |
| Uses APT package manager | Uses DNF package manager |
| Large community | Enterprise support compatibility |
| Very stable | Very stable |
| Easier for beginners | More common in enterprise environments |
| Huge software repository | Strong Red Hat ecosystem compatibility |

### Conclusion

Debian is an excellent choice for learning Linux administration because of its simplicity, documentation, and stability. Rocky Linux is more focused on enterprise environments and Red Hat compatibility.

---

## AppArmor vs SELinux

### AppArmor

Advantages:
- Easier to configure
- Simpler syntax
- Less complex
- Enabled by default on Debian

Disadvantages:
- Less granular control
- Path-based security

### SELinux

Advantages:
- Very powerful
- Fine-grained security
- Widely used in enterprise systems

Disadvantages:
- More difficult to configure
- More complex policies
- Steeper learning curve

### Conclusion

Debian uses **AppArmor** by default because it is simpler to manage while still providing strong security.

---

## UFW vs firewalld

### UFW

Advantages:
- Very simple commands
- Easy to learn
- Lightweight
- Default firewall tool on Debian

Disadvantages:
- Fewer advanced features

### firewalld

Advantages:
- Dynamic firewall management
- Rich rule system
- Zones support

Disadvantages:
- More complex
- Better suited for enterprise environments

### Conclusion

UFW is ideal for this project because it is simple, lightweight, and sufficient for the required firewall configuration.

---

## VirtualBox vs UTM

### VirtualBox

Advantages:
- Free
- Cross-platform
- Easy to use
- Excellent documentation

Disadvantages:
- Slightly slower than native virtualization
- Requires extensions for some features

### UTM

Advantages:
- Optimized for Apple Silicon
- Simple interface
- Uses Apple's virtualization framework

Disadvantages:
- Mainly designed for macOS
- Less common in Linux courses

### Conclusion

VirtualBox is the preferred virtualization software for this project because it is widely supported and compatible with the 42 evaluation process.

---

# Instructions

## Installation

1. Create a Debian virtual machine.
2. Configure encrypted LVM during installation.
3. Install only the required packages.
4. Install OpenSSH.
5. Configure SSH to use a custom port.
6. Disable root SSH login.
7. Install and configure UFW.
8. Configure password policies.
9. Configure sudo.
10. Create the required users and groups.
11. Configure the monitoring script executed by cron.

---

## Useful Commands

### Check hostname

```bash
hostnamectl
```

### Check users

```bash
getent passwd
```

### Check groups

```bash
getent group
```

### Check sudo

```bash
sudo -l
```

### Check firewall

```bash
sudo ufw status
```

### Check SSH

```bash
sudo systemctl status ssh
```

### Check partitions

```bash
lsblk
```

### Check encrypted devices

```bash
lsblk -f
```

### Check cron

```bash
crontab -l
```

---

# Resources

## Documentation

- Debian Documentation — https://www.debian.org/doc/
- Debian Administrator's Handbook — https://debian-handbook.info/

---

## AI Usage

- Explain Linux administration concepts.
- Clarify differences between Debian and Rocky Linux.
- Explain AppArmor, SELinux, UFW, and firewalld.
- Review and improve the README structure and wording.
