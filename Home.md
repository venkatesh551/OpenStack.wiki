Welcome to the OpenStack wiki!

## Mirantis OpenStack Installation on VirtualBox

1. Install VirtualBox  
In CentOs:     
   _cd /etc/yum.repos.d_         
   _wget http://download.virtualbox.org/virtualbox/rpm/rhel/virtualbox.repo_          
   _yum -y install VirtualBox-4.3_     
2. Download and install the extension pack as follows:   
  _cd /tmp_  
  _wget http://download.virtualbox.org/virtualbox/4.3.12/Oracle_VM_VirtualBox_Extension_Pack-4.3.12-93733.vbox-extpack_    
 _sudo VBoxManage extpack install Oracle_VM_VirtualBox_Extension_Pack-4.3.12-93733.vbox-extpack_  
3. Download VirtualBox Scripts and Extract it	
  _wget https://software.mirantis.com/load/6-0-vbox/_    
  _unzip vbox-scripts-6.0.zip_    
4.  Download Mirantis OpenStack ISO image from  https://software.mirantis.com/openstack-download-form/
 and place it under 'iso/' directory of virtualbox scripts directory
5. If the Server where you run VirtualBox is not running GUI (e.g., X11), or if you want to work on over a remote desktop connection to server,   
set the _headless=1_   in config.sh   
If you want to change settings (number of OpenStack nodes, CPU, RAM, HDD), then change the values in "config.sh".  
 Run “./launch.sh” (or "./launch_4GB.sh", "./launch_8GB.sh" or "./launch_16GB.sh" according to your system resources)  
Please find the sample script for Server having 130GB RAM and 32 Cores : [sample config.sh](https://github.com/venkatesh551/OpenStack/wiki/Sample-config.sh)
6. Login to Fuel Dashboard available at http://10.20.0.2:8000/ and create OpenStack environment(s)  

### Creating Multiple OpenStack Environments

1. Click on the Add Environment Button 
2. Add nodes and assign them roles 
3. Make sure you use non-overlapping public IP and floating IP ranges between your environments and non-overlapping VLANs for other networks 
4. Do network test (click on test button)
5. Push the button Deploy
Now, OpenStack Environment has been created successfully.

### Accessing Internet from VM Instances

If you want to enable Internet access on VMs that are provisioned by OpenStack, you must configure NAT on the host machine  
Run the command:  
_sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE_

### Connectivity to the VM Instances from Client’s

To access VMs managed by OpenStack, you must provide IP addresses from the Floating IP range. When the OpenStack environment is deployed and VM is provisioned there, you have to associate one of the Floating IP addresses from the pool with this VM, whether in Horizon or via Nova CLI. By default, OpenStack blocks all the traffic to the VM. 

To allow the connectivity to the VM, we need to configure security groups. This can be done in Horizon or from the OpenStack Controller.
Run the following commands from the OpenStack controller Node to allow ICMP and SSH traffic to pass on to the VM   

_source /root/openrc_      
_nova secgroup-add-rule default icmp -1 -1 0.0.0.0/0_     
_nova secgroup-add-rule default tcp 22 22 0.0.0.0/0_ 