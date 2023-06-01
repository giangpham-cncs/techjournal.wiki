### Credentials:
* Foster-synology (192.168.3.10): 350guest - Sys350G!
* HyperVisor (192.168.3.38): cncs-sysadmin - sickeGumanC
* ESXi (192.168.3.23): root - Fall2020@

### Week 1&2 - ESXi Setup
* Access the server console via IPMI (https://super-ipmi13.cyber.local/)
  * Username: cncs-sysadmin
  * Password: sickeGumanC
* Mount a virtual CDROM from the course SMB Server
  * On the top tab - Virtual Media - CD ROM Image
  * Share Host = foster-synology.cyber.local
  * Path to Image = \SYS350-SHARE\ESXI.iso
  * User (optional) = 350guest
  * Password (optional) = Sys350G!
* Install ESXI 6.7x
  * Follow the link to install ESXi 6.7: https://techexpert.tips/vmware/vmware-esxi-server-installation/
* Configure Management Network
  * IPv4 address: 192.168.3.23
  * Subnet Mask: 255.255.255.0
  * DNS: 192.168.4.4 - 192.168.4.5
  * Default Gateway: 192.168.3.250
* Access Via ESXI Web Interface (DCUI) (https://192.168.3.23)
  * Username: root
  * Password: Fall2020@
* Configure Available Datastores
  * On Datastore1 - Datastore browser - Upload VyOS, Win10 Server, XUbuntu, and Nested ESXi iso
* Configure vSwitch for Nested-LAN
* Configure Port Group for Nested-LAN
  * Create new Port Group and link Virtual Switch to Nested-LAN 
* Rename VM Network Port Group to CYBER
* Deploy VyOS - Named FW01
  * Set Network interface to Nested-LAN and CYBER
  * https://univirt.wordpress.com/2020/04/29/a-basic-lab-setup-using-vyos-on-vsphere/
  * log in with username: vyos password: vyos
  * configure
  * delete interfaces ethernet eth0 address dhcp
  * set interfaces ethernet eth0 address 192.168.3.53/24
  * set service ssh listen-address 192.168.3.53
  * set protocols static route 0.0.0.0/0 next-hop 192.168.3.250
  * commit
  * save
  * configure
  * set system login user vyos authentication plaintext-password Fall2020@
  * set interfaces ethernet eth1 address 10.0.17.2/24
  * set nat source rule 10 description 'NAT to CYBER.LOCAL'
  * set nat source rule 10 outbound-interface eth0
  * set nat source rule 10 source address 10.0.17.0/24
  * set nat source rule 10 translation address masquerade
  * set service dns forwarding allow-from 10.0.17.0/24
  * set service dns forwarding listen-address 10.0.17.2
  * set service dns forwarding system
  * set system host-name giang-fw01
  * set system name-server 192.168.4.4
  * set system name-server 192.168.4.5
  * commit
  * save
* Deploy AD01
  * Set Network Interface to Nested-LAN
  * Use sconfig to configure network
    * IP: 10.0.17.4
    * Subnet: 24
    * Gateway: 10.0.17.2
    * DNS: 10.0.17.2
  * http://vbrainstorm.com/installing-windows-server-2019-on-esxi-6-7/
* Deploy MGMT01
  * Set Network Interface to Nested-LAN
  * IP: 10.0.17.100
  * Subnet: 24
  * Gateway: 10.0.17.2
  * DNS: 10.0.17.2
* Deploy ESXI01
  * Create VM
     * Deploy OVF/OVA - Name the VM - Drop the IOS file - Select Storage - Accept the license - Set VM Network to Nested-LAN - Configure network/hostname/password
  * IP: 10.0.17.20
  * Subnet: 24
  * Gateway: 10.0.17.2
  * DNS: 10.0.17.2
* Deploy ESXI02
  * Create VM
     * Deploy OVF/OVA - Name the VM - Drop the IOS file - Select Storage - Accept the license - Set VM Network to Nested-LAN - Configure network/hostname/password
  * IP: 10.0.17.21
  * Subnet: 24
  * Gateway: 10.0.17.2
  * DNS: 10.0.17.2
* Deploy ESXi03
  * Create VM
     * Deploy OVF/OVA - Name the VM - Drop the IOS file - Select Storage - Accept the license - Set VM Network to Nested-LAN - Configure network/hostname/password
  * IP: 10.0.17.22
  * Subnet: 24
  * Gateway: 10.0.17.2
  * DNS: 10.0.17.2

### Week 3 - vCenter
* Configure DNS server on AD01
  * https://computingforgeeks.com/install-and-configure-dns-server-in-windows-server/
  * Go to DNS Manager - Configure DNS Server
  * Go with the first option “Create a forward lookup zone…”, and then click the “Next” button. When the wizard asks “Which DNS server maintains your primary forward lookup zone?”, select “This server maintains the zone” and click “Next”
  * On the Zone Name page, enter “giang.local” and click “Next”
  * On the Zone File page, select the first option to create a new file, if it has not been automatically selected and the name not seen, then type “giang.local.dns” and then click “Next”
  * Select the “Do not allow dynamic updates” and click “Next”
  * On the Forwarders page, since this server will also act as a forwarder (in case needed), select “Yes, it should forward…..” and then type the IP address of 10.0.17.2
  * Open your giang.local zone by clicking on it from the DNS Manager, and then right click to add a “New Host (A or AAA)”
  * Now right click on the “Reverse Lookup Zones” folder in the DNS Manager and select “New Zone...”. The configuration wizard will start, just click next to move on. On the “Zone Type” page select “Primary” and then click “Next”
  * Select the “IPv4 Reverse Lookup Zone” and click “Next”. Now on the “Reverse Lookup Zone Name” let us first configure the reverse zone for our Management network (10.0.17)
  * Leave the rest of the settings to their defaults and then click on the “Finish” button
  * Jump into that zone and start adding our first reverse pointer (PTR) records. All you need to do is right click and select the “New Pointer (PTR)”
* Deploy VCSA with FQDN
  * https://virtualizedtaylor.com/2018/09/10/vcenter-part-1-installation/
  * https://virtualizedtaylor.com/2018/09/11/vcenter-part-2-configuration/
* Add a new Datacenter, Cluster, Host
  * In the new datacenter, add new Cluster named SYS350
  * In new Cluster, add nested hosts (10.0.17.20, 10.0.17.21, 10.0.17.22)
* Add License
* Configure SSO Domain, Named User Account

### Week 4 - Deploying Host Profiles
* On the Nested Cluster, right-click on the ESXi host - Host Profile - Extract Host Profile
* Give host profile a name and description
* Host profile created will be located in the vSphere Client - Host Profile
* Click on Host Profile Name - Actions - Edit Host Profile
* Apply 5 changes to host profiles and copy them to other host profiles
* On the Nested Cluster, click on the host profile - Configure - Host Profile - Attach host profile
* Host profiles are now attached to the host, click on Check Compliance, and the hosts are shown not compliance
* To compliance, select all hosts - click on Remediate - Pre-check Remediation
* When hosts are ready for remediate, click on Remediate - Remediate, hosts are now in compliance

* Reference can found at https://masteringvmware.com/how-to-create-and-apply-host-profile-step-by-step/

### Week 5
* Configure Distributed Switch and Add Hosts:
  * https://www.nakivo.com/vmware-backup/vmware-distributed-switch-configuration/
* Static Binding and Ephemeral Binding
  * Static binding: Assign a port to a virtual machine when the virtual machine connects to the distributed port group
  * Ephemeral binding: Assign a port to a virtual machine the first time the virtual machine powers on after it is connected to the distributed port group
  * The difference between Ephemeral and Static is that Ephemeral allows you to assign “new ports” to new virtual NICs or virtual machines
  * Should use Static binding:
    *  Port state persistence helps in troubleshooting network issues
    * Helps Firewall/IDS/IPS devices that need state full ports
    * Monitoring and Accounting application traffic
    * Port state migrated with vMotion
* Add VMkernel to Nested ESXi Instance
  * Under Nested Clusters - Click on nested host - Configure - Networking - VMKernel adapters
  * Add Networking
  * Select VMKernel Network Adaptor for connection type
  * At Select target device, select an existing Standard Switch, Browse to vSwitch0
  * At Port Properties, give it a name, select vMotion for (10.0.17.3X) or vSAN (10.0.17.4X)
  * Enter IPv4 address
    * vMotion - 10.0.17.30,31,32/24 - 10.0.17.2
    * vSAN - 10.0.17.40,41,42/24 - 10.0.17.2

* Resources:
  * https://docs.vmware.com/en/VMware-vSphere/6.7/vsphere-esxi-vcenter-server-67-networking-guide.pdf (Links to an external site.)
  * https://virtualizedtaylor.com/2020/05/21/migrate-vmnics-from-vds-to-vss-with-esxcli-no-vcenter/ (Links to an external site.)

### Week 6 - TrueNAS
* Enable Promiscuous Mode, Forged Transmits and Mac Address Changes on your Nested LAN
 * On ESXi - Networking - SYS350-Nested-LAN - Edit -  Security - Accept mode for all of them
* Configure ESXi and TrueNAS Core (https://www.servethehome.com/building-a-lab-part-3-configuring-vmware-esxi-and-truenas-core/)
* Download TrueNAS iso on MGMT01 (https://www.truenas.com/download-truenas-core/)
* On MGMT01, go to ESXi (192.168.3.23) and upload TrueNAS iso into Datastore2
* Create new VM
  * On Select name and guest OS: 
    * Guest OS family: other
    * Get OS version: Other 64-bit
  * Network: Nested-LAN
  * IP: 10.0.17.50, Subnet: 24, Default gateway: 10.0.17.2
  * Hardware: 6 x 50GB drive
* Create and manage pools (https://www.ixsystems.com/documentation/truenas/11.3-U3.2/storage.html)
* Create ISCSI (https://manjaro.site/how-to-create-iscsi-target-on-truenas/)
* Configure Read/Write ISCSI (https://www.ixsystems.com/documentation/truenas/11.3-U3.2/sharing.html#block-iscsi)
* Configure Read/Write NFS (https://www.ixsystems.com/documentation/truenas/11.3-U3.2/sharing.html#unix-nfs-shares)
* Enable ISCSI and NFS Services in TrueNAS
  * On the Services tab - running iSCSI and NFS - Check Start Automatically box
  * Edit iSCSI
  * Edit NFS
    * Sharing - Unix Shares (NFS) - Edit
    * Path: /mnt/NFS
    * Enable check box
    * In Advance Options, set Authorized Network to 10.0.17.0/24
* Enable and configure iSCSI Software Adapters and NICs
  * On the Nested Host - Configure - Storage Adapters - Add Software Adapters - Add software iSCSI adaptor
  * On iSCSI adapter - go to Dynamic Discovery - Add iSCSI server IP address
  * On Network Port Binding - Add VMkernel-vSAN
* Configure ISCSI Datastore named TRUENAS-ISCSI on all Nested Hosts
  * On Nested Host - Actions - Storage - New datastore
  * Type: VMFS
  * Name: TrueNAS-iSCSI
  * VMFS version: VMFS 6
  * Partition configuration
  * Finish
* Configure NFS Datastore named TRUENAS-NFS on all Nested Hosts
  * Type: NFS
  * NFS version: NFS 3
  * Name: TrueNAS-NFS, Folder: /mnt/NFS, Server: 10.0.17.50
  * Finish
### Week 7
### Week 8 - VM Customization
* Register physical ESXi to vCenter
  * Under vcsa01.giang.local, create a new datacenter named ESXi-350
  * Add Host - Enter IP address (192.168.3.23)
  * Enter Username (root) and password (Fall2020@)
* Create Windows Server template
  * At Step 6, select a guest OS, select Windows for OS family, Server 2016 or later for OS Version
  * At Step 7, select Nested-LAN for Network, select Windows Server 2019 ISO for CD/DVD Drive (server iso download at 192.168.3.10 and upload to datastore)
  * VMware tools installation - Mount VMware tool - Go to D Drive and install the drive - Restart the computer and refresh the vCenter
* VM Customization Specifications
  * https://geek-university.com/vmware-esxi/customize-guest-os/
  * Change SID 
  * Admin Password
  * Time Zone 
  * IP Address (Ask During VM Deployment) 
  * DNS Server 
  * Gateway (Ask During VM Deployment) 
  * Owner 
  * Domain Join
* After deploying a new VM - right click - Template - Convert to Template
* Deloy a VM from this template
  * https://www.nakivo.com/blog/vm-templates-a-to-z/

### Week 9 - Site Recovery Manager HOL
* Visit the HOL link (Links to an external site.) and search for: HOL-2105-01-SDC. Once you locate the lab click the enroll button. If you do not have a VMware Account, you will need to create one during the "Enroll" Process. You will be completing the first 3 Modules of this Hands-On-Lab. 
* https://docs.google.com/document/d/11jvyAcogP2lijM_ot0P-PjC89yWeMGUAEUzKY4_rt3g/edit?usp=sharing

### Week 9 - vMotion
* Create VM on ESXi01
  * Named TEST01
  * Linux OS, Other Linux 64-bit
  * Datastore iSCSI
  * Disk 2GB, RAM 512MB
  * CPU, Memory, Network can leave the default
* Configure vMotion VMkernel
  * Under Nested Clusters - Click on nested host - Configure - Networking - VMKernel adapters
  * Add Networking
  * Select VMKernel Network Adaptor for connection type
  * At Select target device, select an existing Standard Switch, Browse to vSwitch0
  * At Port Properties, give it a name, select vMotion for 10.0.17.3X
  * Enter IPv4 address
  * vMotion - 10.0.17.30,31,32/24 - 10.0.17.2
* 3-node Nested ESXi Cluster
* DRS Enables
  * On the Nested - Configure - vSphere DRS
  * Edit
  * Turn on vSphere DRS and set Automation Level to Fully Automated
* Migrate TEST01 from ESXi01 to ESXi02 (Nested hosts must exit maintenance mode before proceeding)
  * Select migration type: Change both compute resource and storage
  * Select compute resource: vcsa01 - Nested-350 - Nested - 10.0.17.21 (ESXi-02)
  * Select storage: TrueNAS-iSCSI
  * Select network: default
  * Ready to complete
 * VM Console: Host assigned to 10.0.17.21
 * Recent Task: Relocate virtual machine - Completed
 * Cluster Stats: Cluster assigned to Nested
 * Power Status: The VM is currently off and ready for Power on, and able to Launch the console
 * OS version and OS family stay the same
 * What changes: Host

### Week 10 - TrueNAS Decommission
* Unmount/Delete NFS and ISCSI Datastores
  * Storage - Nested-350
  * Right-click and Unmount Datastore
  * Delete Datastore
* Remove ISCSI Configuration and Software Adapter
  * On Hosts and Clusters - Click on Nested host - Configure - Storage Adaptor
  * Click on iSCSI Adaptor - Disable
  * Reboot to apply
* Remove vSAN VMK Adapter
  * On Hosts and Clusters - Click on Nested host - Configure - VMkernel adaptors
  * Click on vSAN - Remove
* Delete TrueNAS Virtual Machine
  * On physical ESXi - Virtual Machines
  * Click on NAS01 - Actions - Power Off - then Remove from Inventory

### Week 10 - vCenter - ESXi Upgrade
#### vCenter
* Log into vCenter Appliance Management Interface
  * https://vcsa01.giang.local:5480/ui
  * Username: administrator@SYS350.local
  * Password: Fall2020@
* On the left pannel - Update
* Select the target version for update: 6.7.0.47000
* Click on Pre-update checks for estimated downtime
* Click on Stage and Install Update
  * Accept the agreement - Click Next
  * Back up vCenter Server - Finsish
#### ESXi
* Create Custom ESXI Baseline within VMware Update Manager
* Attached and Remediate Baseline against 3 x Nested ESXi Hosts
* Target Version is Patched (Critical Updates) ESXI 6.7
### Week 11 - Management Automation
#### Option 1: 
* Install PowerCLI (and PowerShell) on MGMT01.  
  * Install PowerShell: "sudo snap install powershell --classic"
  * Install PowerCLI: "Install-Module Vmware.PowerCLI"
 * Ignore certification check: "Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -Confirm:$false"
 * Connect to vSphere client (vcsa01): "Connect-VIServer -Server vcsa01.giang.local"
   * Username: administrator@sys350.local
   * Password: Fall2020@
 * Display all Hosts: "Get-VMHost"
 * Display all VMs of the hots: "Get-VMHost -Name [name] | Get-VM
 * Display Vmware Distribution Switch: "Get-VDSwitch"
 * Display network adapter: "Get-NetworkAdapter -VM [name]"
 * Display VMs on specific port group: "Get-VM | Where-Object { $PSItem | Get-NetworkAdapter | where {$_>networkname -match ["name_port_group"] })}
* VMScript 
  * "Invoke-VMScript -VM [name_of_VM] "dir C:\"
  * "Invoke-VMScript -VM [name_of_VM] "hostname"
  * "Invoke-VMScript -VM [name_of_VM] "whoami"
* Disconnect: "Disconnect-VIServer -Server vcsa01.giang.local"
#### Create a PowerCLI script that automates aspects of vSphere management. Your script may do some of the following tasks: 
* Deploying OVA's
* Creating vSwitches and Creating Port Groups
  * Create temp vSwitch on host 192.168.3.23: "New-VirtualSwitch -VMHost 192.168.3.23 -Name vSwitchTemp -NumPort 64 -nic vmnic4 -mtu 9000
  * Create temp Port-Group on host 192.168.3.23: "Get-VMHost 192.168.3.23 | Get-VirtualSwitch -name vSwitchTemp | New-VirtualPortGroup -Name PortGroupTemp -VLanID 5
* Create Vmkernel on Nested host: "New-VMHostNetworkAdapter -VMhost 10.0.17.20 -PortGroup FaultTolerance -VirtualSwitch vSwitchTemp -IP 10.0.17.30 -SubnetMask 255.255.255.0 -FaultToleranceLoggingEnabled $True" 
* Export all VM Settings to a CSV and save on the Desktop
  * "Get-VM | Export-Csv -path "Desktop\vmprofile.csv" -NoTypeInformation
* Configuring NTP on ESXi Nested Host 
  *  Check NTP service status
    * Get-VMHost | Get-VmHostService | Where-Object {$_.key -eq “ntpd”}
  * Start NTP service on all Nested Hosts
    * Get-VMHost | Get-VmHostService | Where-Object {$_.key -eq “ntpd”} | Start-VMHostService
  * Add NTP service to all Nested Hosts
    * Get-VMHost | Add-VMHostNtpServer 10.0.17.20, 10.0.17.21, 10.0.17.22
  * Verify NTP
    * Get-VMHost 10.0.17.20 |Get-VMHostNtpServer
  * Configure NTP Policy
    * Get-VMhost | Get-VmHostService | Where-Object {$_.key -eq “ntpd”} | Set-VMHostService -policy “automatic”
* Configure root password on ESXi Nested Hosts
  * Connect to the server: "Connect-VIServer -server 10.0.17.20"
    * Username: root
    * Password: Fall2020@
  * Change root password from Fall2020@ to Spring2020@: 
* Configure DNS on Nested Hosts
  * Get-VMHost -Name 10.0.17.20 | Get-VMHostNetwork | Set-VMHostNetwork -DnsAddress 8.8.8.8,8.8.4.4

### Week 12 - ADDS
#### DC01 (or AD01) (10.0.17.4 - pham.local)
* On DC01 - New Roles and Features - ADDS - Click Next until the Installation process has been completed
* After Installation - Click on "Promote this server to a domain controller"
  * Deployment config: Add a new forest: pham.local
  * DC options: DSRM password - Fall2020@
  * Click Next until the Installation process has been completed
* Create privilege user (non-ADM)
  * Tools - AD Users and Computers - pham.local - Users
  * Right-click on Users - New - User
  * User logon name: giang.pham@pham.local
  * Password: Fall2020@
* Create AMD user
  * Tools - AD Users and Computers - pham.local - Users
  * Right-click on Users - New - User
  * User logon name: giang.pham-adm@pham.local
  * Password: Fall2020@
  * Right-click on the user - Add to group - Enter "Domain Admins" and click OK
#### ADFS (10.0.17.5 - pham.local)
* Create new Windows Server VM
  * Create new VM
  * Named ADFS - Windows OS Family - Server 2016 or later (64bit) OS Version
  * Datastore2
  * Network: Nested-LAN
  * CD/DVD Drive: Windows Server 2016 ISO (download from 192.168.3.10)
* Add DNS server roles
  * Add Roles and Features
  * Installation types: Role-based or feature-based installation
  * Server selection: Select server from sever pool
  * Server role: DNS server - Click Next until the installation complete
* Add ADDS server roles
  * Add Roles and Features
  * Installation types: Role-based or feature-based installation
  * Server selection: Select server from sever pool
  * Server role: ADDS - Click Next until the installation complete
* After Installation - Click on "Promote this server to a domain controller"
  * Deployment config: Add a domain controller to an existing domain - Enter domain (pham.local) and credential of DC01
  * DC options: DSRM password - Fall2020@
  * Click Next until the Installation process has been completed
* Configure DNS
  * DNS Manager - ADFS.pham.local
  * Configure Forward Lookup Zone
  * Configure Reverse Lookup Zone
* Create privilege user (non-ADM)
  * Tools - AD Users and Computers - pham.local - Users
  * Right-click on Users - New - User
  * User logon name: giang.pham@pham.local
  * Password: Fall2020@
* Create AMD user
  * Tools - AD Users and Computers - pham.local - Users
  * Right-click on Users - New - User
  * User logon name: giang.pham-adm@pham.local
  * Password: Fall2020@
  * Right-click on the user - Add to a group - Enter "Domain Admins" - Check name and click OK
* Create Two New Groups in Active Directory for VCENTER_ADMIN and VCENTER_READ_ONLY
  * Make your Admin Account a member of VCENTER_ADMIN and your standard account a member of VCENTER_READ_ONLY
* Integrate vCenter Authentication with Active Directory and Assign the Appropriate permissions to your two new AD Groups (Admin -> VCENTER_ADMIN, Read Only -> VCENTER_READ_ONLY)
  * In vSphere Client - Menu - Administration - SSO - Configuration
    * Active Directory Domain tab - Add domain "pham.local" - reboot the vcsa to apply the change
    * At Identity Sources tab - Add Identity source - Type (AD) - Enter domain name - Use machine account
  * In vSphere Client - Menu - Access Control - Global Permission
    * Add Permission
      * User: pham.local
      * VCENTER_ADMIN - Role Administrator
      * VCENTER_READ_ONLY - Role Read-only

### Week 13 - ADCS/ADFS
#### [ADCS](https://www.virtuallyboring.com/setup-microsoft-active-directory-certificate-services-ad-cs/)
* Install and Configure CA Role with Service Account
* Configure new Server Template
* Enable and Enforce Auto Enroll
#### [ADFS](https://www.virtuallyboring.com/how-to-setup-microsoft-active-directory-federation-services-adfs/)
* Install and Configure ADFS with Service Account
* Generate and Import Certificate for ADFS that points to ADFS.yourdomain.tld ([Link](https://nolabnoparty.com/en/adfs-3-0-ssl-certificate-signing-request-pt-2/))
* Bind ADFS to the Domain (Should already be completed since its a DC)
* Enable KDS Root Key
* Enable Device Registration
* Enable Test Sign in Page ([Link](http://www.the-teqnician.nl/wp/2017/01/adfs-on-w2016-idpinitiatedsignon-aspx-page-is-by-default-disabled/))
### Week 14
### Week 15