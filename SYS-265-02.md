## Week 1 - Lab: Routing & Windows

## Week 2 - Lab: Network Management (SNMP)
* Enable SNMP service on pfSense (http://10.0.5.2)
* * Restart
* Install and test SNMP on nmon01-giang
* * sudo yum install net-snmp-utils
* * snmpwalk -Os -c SYS265 -v2c fw01-giang system
* Install SNMP server (SNMPD) on web01
* * sudo yum install net-snmp-utils net-snmp
* Configuration snmp conf
* * Move: sudo mv /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.old
* * Create new: sudo touch /etc/snmp/snmpd.conf
* * Edit new snmp: sudo nano /etc/snmp/snmpd.conf

     * com2sec myNetwork 10.0.5.0/24 SYS265
     * group myROGroup v2c myNetwork
     * view all included .1 80
     * access myROGroup "" any noauth exact all none none

* * systemctl enable/start/status snmpd
* On firewall, allow port 161/udp or snmp service
* * sudo firewall-cmd --zone=public --add-port=161/udp --permanent
* * sudo firewall-cmd --reload
* Install SNMP srvice on AD01
* * add snmp service feature on AD01 using Server Manager on MGMT
* Install SNMP Tools on MGMT01
* * add snmp tools Remote Administration feature on MGMT
* Enable Remote Management on AD01
* * fix: enable COM+ Network Access (DCOM-In) and Remote Advance Log Management group
* * * invoke powershell with AD01 from mgmt01
* * * * enter-PSSession -ComputerName ad01-giang.giang.local
* * * Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True
* SNMP Security Service Properties on AD01
* * add: SYS265
* * add: nmon01-giang for SNMP packets
* Query AD01 from nmom01
* * snmpwalk -Os -c SYS265 -v2c ad01-giang | wc -l
* * snmpwalk -Os -c SYS265 -v2c ad01-giang system
* Capturing snmp packets nmon01 -> web01
* * On web01: sudo tcpdump -i ens192 port 161 -c10 -AAA
* * On nmon01: snmpwalk -Os -c SYS265 -v2c web01-giang system
* * back to web01 and check

## Week 4 - New CentOS 8
* Login with: root/Ch@mpl@1n!20 
* Active web console: systemctl enable --now cockpit.socket
* Configuration network:
* * IP: 10.0.5.123/24
* * DNS:10.0.5.5
* * Gateway: 10.0.5.2
* Set hostname to test-giang
* Create new username and password
* Disable root ssh access
* * sudo nano /etc/ssh/sshd_config
* * PermitRootLogin No
* Change IP address using nmcli
* * nmcli con mod ens192 ip4 10.0.5.234/24
* * nmcli con up ens192
* Join to giang.local domain
* Add domain admins group to the sudoers
* Add web01 to the dashboard

## Week 5 - Docker
* Configuration
* * SYS265-LAN
* * IP: 10.0.5.12/24
* * Gateway: 10.0.5.2
* * DNS: 10.0.5.5
* * Hostname: docker01-giang
* * Use netplan to configure a static IP address using 50-cloud-init.yaml
* * update cloud.cfg
* * configure /etc/hosts file
* * add sudo user
* * disable ssh login
* On mgmt01-giang: add A and PTR records to DNS
* Install docker - https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04
* * sudo apt update
* * sudo apt upgrade
* * sudo apt install apt-transport-https ca-certificates curl software-properties-common
* * curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
* * sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
* * sudo apt update
* * apt-cache policy docker-ce
* * sudo apt install docker-ce
* * Docker command without sudo: sudo usermod -aG docker ${USER}
* Install docker-compose - https://docs.docker.com/compose/install/
* * sudo apt-get update
* * sudo apt-get upgrade
* * sudo curl -L "https://github.com/docker/compose/releases/download/1.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
* * * check new version: https://github.com/docker/compose/releases
* * change file permission: sudo chmod +x /usr/local/bin/docker-compose
* * verify: docker–compose –version
* Dockerize Wordpress - https://docs.docker.com/compose/wordpress/
* * create directory: mkdir my_wordpress
* * go to new directory: cd my_wordpress
* * create new yml file: touch docker-compose.yaml
* * edit yml file: sudo nano docker-compose.yaml
* * docker-compose up -d
* * go to web browser: http://localhost:8000/

## Week 6 - Git and Linux SSH Script
* On Docker01 
* * Clone git: git clone https://github.com/giangpham-cncs/giang.pham-techjournal
* * Create a directory with the local repository: /home/giang/giangpham-cncs/giang.pham-techjournal/SYS265/docker01
* * * In docker01, must include: 50-cloud-init.yaml, cloud.cfg, docker-compose.yaml, docker.txt, hosts
* * Replace username and email:
* * * .../docker01$ git config user.email giang.pham@mymail.champlain.edu
* * * .../docker01$ git config username giangpham-cncs
* * * .../docker01$ git commit -m "add a readme"
* * * .../docker01$ git push
* On mgmt01
* * Install Git
* * Clone repo: git clone https://github.com/giangpham-cncs/giang.pham-techjournal
* * Login to Git with username & password
* * Create mgmt01 file in SYS265: /home/giang/giangpham-cncs/giang.pham-techjournal/SYS265/mgmt01
* Clone reposity on Docker01 with Git Pull
* * .../giang.pham-techjournal$ git status
* * .../giang.pham-techjournal$ git pull
* Clone Git to web01
* * In SYS265, create new directories: .../SYS265$ mkdir -p linux {public-keys,centos7}
* * .../linux$ nano centos7/secure-ssh.sh
* * .../linux$ chmod +x centos7/secure-ssh.sh
* On web01
* * Create a RSA keypair: ssh-keygen -t rsa -C "sys265"
* * Git add ., commit and push to upload
* Clone git on Docker01: .../giang.pham-techjournal$ git pull
* On Docker01
* * .../giang.pham-techjournal$ sudo useradd -m -d /home/week6 -s /bin/bash sys265
* * .../giang.pham-techjournal$ sudo mkdir /home/week6/.ssh
* * .../giang.pham-techjournal$ sudo cp SYS265/linux/public-keys/id_rsa.pub /home/week6/.ssh/authorized_keys
* * .../giang.pham-techjournal$ sudo chmod 700 /home/week6/.ssh
* * .../giang.pham-techjournal$ sudo chmod 600 /home/week6/.ssh/authorized_keys
* * .../giang.pham-techjournal$ sudo chown -R week6:week6 /home/week6/.ssh
* Test web01 --> docker01: ssh week6@docker01-giang
* Modify secure-ssh.sh, create a passwordless user
* Disable root login: sudo nano /etc/ssh/sshd_config
