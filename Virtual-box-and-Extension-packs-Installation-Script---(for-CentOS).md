```bash
#!/bin/bash 
echo "Virtual Box Installation Started"
cd /etc/yum.repos.d
wget http://download.virtualbox.org/virtualbox/rpm/rhel/virtualbox.repo
yum -y install VirtualBox-4.3
echo "Virtual Box Installed Successfully"
echo "Virtual Box Extension packs Installation Started"
cd /tmp   
wget http://download.virtualbox.org/virtualbox/4.3.12/Oracle_VM_VirtualBox_Extension_Pack-4.3.12-93733.vbox-extpack  
VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-4.3.12-93733.vbox-extpack   
echo "Virtual Box Extension Packs Installed Successfully"

```