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
