# **I. Prerequisites**

**Required software:**1) Virtualization software (ex: Virtualbox), 2) Kali Linux ISO (go to _https://www.kali.org/get-kali/#kali-installer-images_)

Item	        Requirement	                    Notes
System RAM	Minimum 4GB (8GB recommended)	    For smooth VM operation.

Disk Space	Minimum 20GB (50GB+ recommended)    For the OS and storing small forensic cases.
Virtualizer	VirtualBox or VMWare Player	    Download the latest version for your host OS.

Kali Linux ISO	Installer Image (64-bit)	    Download from the official [Kali Linux Downloads Page](https://www.kali.org/get-kali/). 

Verification	SHA256 Checksum	                    After downloading the ISO, compare its checksum with the one provided on the Kali site to ensure integrity.


# **II. Virtual Machine Creation**

Click New in the VirtualBox Manager.

Name & OS:

Name: Kali_Forensics_VM (or similar).

Type: Linux

Version: Debian (64-bit)

ISO Image: Point to the Kali Linux ISO file you downloaded.

Hardware:

Base Memory (RAM): Set to at least 4096 MB (4 GB).

Processors (CPU): Set to at least 2 Cores.

Hard Disk:

Size: Set to 50 GB (or more).

Type: VDI (VirtualBox Disk Image) and Dynamically Allocated is standard.

Configure Settings (Crucial for Forensics):

Select your new VM, click Settings, go to Network.

Adapter 1: Change to NAT or Bridged Adapter (for initial updates).

(Forensics Best Practice): When you are ready to analyze evidence, switch the Network Adapter to Host-Only Adapter or Internal Network to completely isolate the VM and prevent accidental network contamination of evidence.


# **III. Kali Linux Graphical Installation**

Start the VM and select Graphical install from the boot menu.

Follow the prompts for:

Language, Location, Keymap.

Hostname: (e.g., kali-forensics)

Domain Name: Leave blank for a home lab.

User/Password: Create a standard (non-root) user account and set a strong password. Do not use the root account for daily tasks.

Disk Partitioning: Select Guided - Use entire disk (the virtual disk you created).

Desktop Environment: Keep the defaults (XFCE is standard).

Install GRUB Boot Loader: Select Yes.

Finish the installation and allow the VM to reboot. Be sure to remove the ISO from the virtual CD drive after installation is complete (VirtualBox may prompt you).

# ** IV. Post-Installation & Tool Verification**

Initial Updates: Open a terminal and run the following commands:

sudo apt update

sudo apt upgrade -y



