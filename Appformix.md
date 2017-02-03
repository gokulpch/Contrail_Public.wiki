# Appformix Installation and Configuration

### Architecture

[![Screen Shot 2016-11-30 at 3.14.03 PM.png](https://s29.postimg.org/cec4000kn/Screen_Shot_2016_11_30_at_3_14_03_PM.png)](https://postimg.org/image/v6nz3kwyr/)

   * Agent monitors resource usage on compute nodes
   * Controller offers REST APIs to configure the system
   * DataManager stores data from multiple Agents
   * Dashboard provides a Web-based user interface
   * An Adapter discovers platform-specific resources and configures Controller
   * Adapters exist for OpenStack, Kubernetes, Amazon EC2

### Requirements

The Controller host, on which the control plane is installed, has the following requirements.

 * CPU: 8 cores (virtual or physical)
 * Memory: 16 GB
 * Storage: 100 GB (recommended)

### Software requirements

 * Docker 1.9.1, installed on Controller host
 * docker-py 1.3.1, installed on Controller host
 * Ansible 1.9.3, httplib2 are needed to run Ansible playbooks

Docker and docker-py will be installed on the controller host only. Ansible playbooks provided by AppFormix will install these components.


### Connectivity

  * One IP address for Controller host.
  * Controller host must have IP connectivity to reach compute nodes.
  * Controller host requires Internet connectivity during installation.
  * Control plane services are distributed as Docker images that are retrieved from a registry hosted by   AppFormix. Optionally, the Docker images may be downloaded and served from a local registry.
  * Dashboard client (in browser) must have IP connectivity to Controller host.

### Agent - Supported platforms

AppFormix Agent runs on a host to monitor resource consumption of the host itself and the virtual machines and containers executing on that host.

  * Ubuntu 14.04
  * Red Hat Enterprise Linux 7.1
  * Red Hat Enterprise Linux 6.5, 6.6
  * CentOS 7.1
  * CentOS 6.5, 6.6

# Installation


***
Install Ansible on Appformix-Controller Node. Ansible will install docker and docker-py on the controller :

    apt-get install python-pip python-dev      #Installs Pip
    
    pip install ansible==1.9.3                 #Installs Ansible 1.9.3

    sudo apt-get install build-essential libssl-dev libffi-dev    #Dependencies

    pip install markupsafe httplib2            #Dependencies

***
On the vRouter/Compute nodes where Appformix agent runs make sure that pyton virtualenv is installed

     apt-get install -y python-pip
     
     pip install virtualenv

***
Enable password less login to facilitate Appformix-Controller node with Ansible to install agents on the nodes. Run the same command on the appformix controller node as well.  
    
     ssh-keygen -t rsa   #Creates Keys

     ssh-copy-id -i ~/.ssh/id_rsa.pub <target_host>    #Copies key from the node to other hosts

***
Use Sample_Inventory file as a template to make a hosts file


     # Example naming schemes are as below:
     #   hostname ansible_ssh_user='username' ansible_sudo_pass='password'

     # List all Compute Nodes
     [compute]
     172.16.70.5                      
     172.16.70.17

     # AppFormix controller host
     #
     # Host variables can be defined to control AppFormix configuration parameters
     # for particular host.  For example, to specify the directory in which MongoDB
     # data is stored on hostname1 (the default is /opt/appformix/mongo/data):
     #
     #   hostname1 appformix_mongo_data_dir=/var/lib/appformix/mongo
     #
     # For variables with same value for all AppFormix controller hosts, set group
     # variables below.
     #
     [appformix_controller]
     172.16.70.119

***
Ensure that all the hosts mentioned in the inventory file are reachable from Appformix Controller

     export ANSIBLE_HOST_KEY_CHECKING=False   # Eliminates interactive experience prompting for Known_Hosts

     ansible -i inventory -m ping all         # Pings all the hosts in the inventory file
***
At top-level of the distribution, create a directory called ‘group_vars’

    mkdir group_vars
***
In group_vars directory, create a file ‘appformix_controller’.  Add the following:
 
    appformix_docker_registry: docker-eng.appformix.juniper.net/    #Docker registry info to pull images
    appformix_license: path/to/appformix-internal-2.0.sig           #Location of License Provided

Every Installation requires an authorized license file
***
To Enable Appformix Contrail_Plugins create a file named 'all' in 'group_vars' directory and add the following:

    appformix_plugins:
     - { plugin_info: 'certified_plugins/contrail_vrouter.json' }

    From 2.2, there are additional plugins available in certified_plugins
     appformix_plugins:
        - { plugin_info: 'certified_plugins/contrail_vrouter.json' }
        - { plugin_info: 'certified_plugins/cassandra_node_usage.json' }
***
Edit /etc/hosts and add the following entry:

    10.87.68.125 docker-eng.appformix.juniper.net
***
Copy "openrc" file from openstack controller node (/etc/contrail/openstackrc) to the Appformix-Controller to authenticate adapter to access admin priviliges over controller services


    root@control1:~# cat /etc/contrail/openstackrc
    export OS_USERNAME=admin
    export OS_PASSWORD=c0ntrail123
    export OS_TENANT_NAME=admin
    export OS_AUTH_URL=http://172.16.80.2:5000/v2.0/
    export OS_NO_CACHE=1

***
Run Ansible with created inventory file

     ansible-playbook -i inventory appformix_openstack.yml

# Upgrade

### Pull the new repo and make any changes in the inventory as required

***
At top-level of the distribution, create a directory called ‘group_vars’

    mkdir group_vars
***
In that directory, create a file ‘appformix_controller’.  Add the following:
 
    appformix_docker_registry: docker-eng.appformix.juniper.net/    #Docker registry info to pull images
    appformix_license: path/to/appformix-internal-2.0.sig    #License Provided
***
To Enable Appformix Contrail_Plugins create a file named 'all' in 'group_vars' directory and add the following:

    appformix_plugins:
     - { plugin_info: 'certified_plugins/contrail_vrouter.json' }
***
Edit /etc/hosts and add the following entry:

    10.87.68.125 docker-eng.appformix.juniper.net
***
Source Openrc File

    export OS_USERNAME=admin
    export OS_PASSWORD=c0ntrail123
    export OS_TENANT_NAME=admin
    export OS_AUTH_URL=http://172.16.80.2:5000/v2.0/
    export OS_NO_CACHE=1

***
Run Ansible with created inventory file (inside the new repo)

     ansible-playbook -i inventory appformix_openstack.yml
***

# Add Appformix Users

***
In groupvars/all add the user information block and run the ansible to install the changes

    appformix_infrastructure_view_roles:
    - 'admin'
    - 'appformix-user'
***
Run the Install:

    ansible-playbook -i inventory appformix_openstack.yml -f <number_of_nodes_to_run_in_parallel>

