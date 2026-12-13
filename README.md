*This project has been created as part of the 42 curriculum by mhadir.*

# Born2beRoot

## Description

Born2beRoot is a system administration project from the 42 curriculum. The goal is to build a small, hardened Linux server inside a virtual machine, following strict rules on partitioning, users, passwords, sudo, SSH and firewalling. Once the base system works, a monitoring script reports the health of the machine to every terminal every 10 minutes.

The project has a mandatory part and a bonus part. This repository covers the mandatory setup and the first bonus feature:

- **Bonus – Partition structure:** a partition layout similar to the reference one, with LVM and encryption.

![Partition layout](images/partitions.png)

### Project design choices

**Operating system.** I chose **Debian** because it is recommended for beginners, it is stable, and its documentation is extensive. Its main advantages are a large community, a simple package manager and a predictable release cycle. Its drawback is that its defaults are less strict than those of Rocky, so more hardening must be done by hand.

**Partitioning.** The disk is encrypted with LVM on top of a LUKS container. The logical volumes separate `/boot`, `/`, `/home`, `/var`, `/srv`, `/tmp`, `/var/log` and swap, so that a log flood or a full temporary directory cannot fill the root filesystem. Sizes are chosen to fit the VM disk without wasting space.

**Security policies.** Password aging and complexity are enforced through `/etc/login.defs` and PAM (`libpam-pwquality`). Sudo is restricted to 3 attempts, shows a custom message, logs every command to `/var/log/sudo/` with TTY mode enabled, and uses a restricted `secure_path`. Root login over SSH is disabled and SSH listens on port 4242.

**User management.** The root account is kept, and a user named `mhadir` is created. It belongs to the `sudo` and `user42` groups.

**Services.** Only the services needed for the server are installed: OpenSSH, UFW and sudo. No graphical server is installed.

**Monitoring.** `monitoring.sh` is a bash script that reads architecture, CPU, memory, disk, LVM state, connections, logged-in users, IP/MAC address and sudo command count. It is scheduled through cron with `wall` so the output reaches every terminal at boot and every 10 minutes.

### Comparisons

**Debian vs Rocky Linux.** Debian is lighter to learn, has a larger package set and frequent updates. Rocky offers long-term stability and enterprise defaults (SELinux, firewalld) but its tooling and documentation are more RHEL-specific.

**AppArmor vs SELinux.** AppArmor confines programs by path and is simpler to write profiles for; it is the default on Debian. SELinux labels every file and process and enforces policy by label, which is more granular and more complex; it is the default on Rocky.

**UFW vs firewalld.** UFW is a simple front-end to iptables with an easy rule syntax, used on Debian. firewalld manages zones and can change rules at runtime without dropping connections; it is used on Rocky.

**VirtualBox vs UTM.** VirtualBox is cross-platform and widely documented, which makes it the default choice on Linux and Windows. UTM is a QEMU-based virtualizer for Apple Silicon Macs and is the practical option there.

## Instructions

### Requirements

- VirtualBox (or UTM on Apple Silicon)
- A Debian ISO (latest stable)

### Installation

1. Create a VM with the instructions in the subject and install Debian with the encrypted LVM partitioning.
2. Configure the users, password policy, sudo rules, SSH on port 4242 and UFW (only port 4242 open).
3. Copy `monitoring.sh` to `/usr/local/bin/` and make it executable:
   ```bash
   sudo chmod +x /usr/local/bin/monitoring.sh
   ```
4. Add it to root's crontab so it runs at boot and every 10 minutes:
   ```bash
   sudo crontab -e
   # add these two lines
   @reboot /usr/local/bin/monitoring.sh
   */10 * * * * /usr/local/bin/monitoring.sh
   ```

### Running

- Connect over SSH: `ssh mhadir@<vm-ip> -p 4242`
- Check the monitoring output manually: `sudo /usr/local/bin/monitoring.sh`
- Stop the script without modifying it: `Ctrl+C` in the terminal where it runs, or stop the cron entry.

### Signature

The `signature.txt` file at the root of this repository holds the SHA-1 signature of the virtual disk, computed as described in the subject.

## Resources

### References

- Debian documentation: https://www.debian.org/doc/
- Sudoers manual: https://www.sudo.ws/docs/man/sudoers.man/
- UFW guide (Ubuntu community): https://help.ubuntu.com/community/UFW
- Rocky Linux documentation: https://docs.rockylinux.org/
- firewalld documentation: https://firewalld.org/documentation/
- AppArmor documentation: https://apparmor.net/
- SELinux user guide (Red Hat): https://access.redhat.com/documentation/
- Cron and `wall` man pages: `man 5 crontab`, `man 1 wall`
- LVM and cryptsetup (LUKS) documentation

### Use of AI

<!-- Describe honestly what you used AI for and which parts it affected. Example: -->
AI was used to explain concepts such as the difference between AppArmor and SELinux and to check the syntax of some sudo and PAM settings. All configuration files, the monitoring script and the write-up were written and tested by me on the virtual machine.