# Cyber-security-internship-task-2
<h3> 1.Install a Linux VM with VirtualBox or configure Windows security settings.</h3>
1.1 Install a Linux VM in VMware

To install a Linux virtual machine (VM) using **VMware Workstation**
1. **Download and install VMware**
   - Get **VMware Workstation**
https://www.vmware.com

2. **Prepare Linux ISO**
   - Download a Linux distribution as an ISO file

3. **Create a new VM**
   - Open VMware → Click **Create a New Virtual Machine**
   - Select **Installer disc image (ISO)** and browse to your Linux ISO
   - Choose **Linux** as the guest OS type and select the specific distribution
   - Allocate resources: **2–4 GB RAM**, **2 CPU cores**, **20–30 GB disk space**
   - Complete the wizard to create the VM

4. **Install Linux**
   - Start the VM → Follow the Linux installer steps
   - Create a user account and complete setup

5. **Install VMware Tools (recommended)**
   - After booting into Linux, go to **VM > Install VMware Tools**
   - Mount the virtual CD and run the installation script in the terminal
   - Reboot the VM to enable enhanced features (better graphics, shared clipboard, drag-and-drop)

6. **Security & performance tips**
   - Disable unnecessary features like shared folders or drag-and-drop if security is a concern
   - Take a snapshot after clean installation for easy rollback
   - Exclude the VM folder from real-time antivirus scanning in Windows for better performance
<h3>2. User Acess || Sudo And Root </h3>
**###  `sudo` and `root` in Linux

- **`root`** is the **superuser account** (UID 0) with full system access. Logging in as root grants unrestricted control.
- **`sudo`** is a **command** that lets authorized users run specific commands as root without logging in as root.

### Key Differences
2.1. **Nature**  
   - `root` is a user account.  
   - `sudo` is a privilege-elevation tool.

2.2. **Authentication**  
   - `su` or root login requires the **root password**.  
   - `sudo` uses the **user’s own password**.

2.3. **Scope**  
   - `sudo` grants **temporary, command-specific** root access.  
   - `su` or root shell provides **ongoing root access** until exited.

2.4. **Security & Auditing**  
   - `sudo` logs all commands (e.g., in `/var/log/auth.log`) and supports granular control via `/etc/sudoers`.  
   - Direct root access lacks individual accountability.

2.5. **Best Practice**  
   Modern systems (like Ubuntu) disable the root account by default and rely on `sudo` for better security and traceability.
**
<h3>3. File Permission (Linux Focus) </h3>
###  Master File Permissions (Linux Focus)

Use `ls -l` to view file permissions, ownership, and group. The output shows:
- **File type** (e.g., `-` for file, `d` for directory)
- **Permissions** in three sets: **owner**, **group**, **others** (e.g., `rwxr-xr--`)
- **Owner** and **group** names

#### chmod – Change Permissions
Use `chmod` to modify read (`r`), write (`w`), execute (`x`) rights.

- **Symbolic mode**:  
  `chmod u+x script.sh` – Adds execute for owner  
  `chmod g-w file.txt` – Removes write for group  
  `chmod o=r config.conf` – Sets read-only for others

- **Numeric (octal) mode**:  
  Each permission has a value: `r=4`, `w=2`, `x=1`  
  `chmod 755 script.sh` → Owner: `rwx` (7), Group: `r-x` (5), Others: `r-x` (5)  
  `chmod 644 file.txt` → Owner: `rw-` (6), Group/Others: `r--` (4)

#### chown – Change Owner and Group
- `chown user file` – Change owner  
- `chown user:group file` – Change owner and group  
- `chown :group file` – Change group only  
- Use `-R` to apply recursively: `chown -R user:group /dir`

<h3> Network & Service Hardening </h3>
### Network & Service Hardening

**Hardening** reduces system vulnerabilities by tightening configurations and minimizing attack surfaces.

#### Firewall
- **Linux**: Use **UFW** (Uncomplicated Firewall):  
  `sudo ufw enable` – activates the firewall  
  `sudo ufw allow ssh` – permits SSH traffic  
  `sudo ufw deny 23` – blocks insecure services like Telnet  
- **Windows**: Enable **Windows Firewall** via settings or PowerShell:  
  `Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True`

#### Manage Services
- **Linux**:  
  - View running processes: `top` or `ps aux`  
  - List open ports: `sudo netstat -tuln` or `ss -tuln`  
- **Windows**: Use **Task Manager** or PowerShell: `Get-Process`

#### Disable Unnecessary Services
- **Linux**:  
  - Stop and disable services:  
    `sudo systemctl stop telnet`  
    `sudo systemctl disable telnet`  
  - Uninstall unused software: `sudo apt remove <package>`  
- **Windows**:  
  - Disable services via **Services.msc** or PowerShell:  
    `Stop-Service -Name "Telnet"`  
    `Set-Service -Name "Telnet" -StartupType Disabled`
    
