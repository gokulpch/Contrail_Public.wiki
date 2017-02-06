# AppFormix Internal Installations

The following steps provide a brief summary of installation steps for
internal installations of AppFormix at Juniper Networks.  The license
requested in the steps below is for INTERNAL USE ONLY on hosts owned
and managed by Juniper Networks.

Please refer to software requirements and installation procedure at,
and review the following notes:

        
        http://docs.appformix.com/getting_started/index.html
        http://docs.appformix.com/installation_openstack/index.html
        


### 1. Download the AppFormix software tarball (~7 MB) from:

        http://dl.appformix.juniper.net/releases/

   For internal installations, there are two options for how to download the
   Docker images for the AppFormix Platform components.

    a. Use internal Docker registry.  This requires network access from
       AppFormix controller host to docker-eng.appformix.juniper.net:443.
       This option will be faster when upgrading.

    b. Load Docker images from a tarball.  The tarball is downloaded to the
       host on which Ansible is executed, and will be copied and used to load
       Docker images on the AppFormix controller host.  For this option,
       download the appformix-docker-images tarball for the release.


### 2. Request a license key from APPFORMIX-KEY-REQUEST@juniper.net.  Please
   indicate that the request is for internal use, and provide the following
   information in your request:

   Group name:
   Target customers or use:
   Cluster type: OpenStack or Kubernetes
   Number of hosts:
   Number of instances:


### 3. AppFormix uses Ansible 1.9.3 to install and upgrade the software.
   Quick steps to install Ansible 1.9.3 on Ubuntu:

        apt-get install python-pip python-dev
        pip install -U ansible==1.9.3 markupsafe httplib2

   Check the version of Ansible installed by executing:

        ansible --version
   

### 4. Be sure that compute hosts and the AppFormix controller host have the Agent
   pre-requisites installed, such as virtualenv.

        http://docs.appformix.com/agent_requirements/index.html


### 5. Follow the OpenStack Installation instructions at

        http://docs.appformix.com/installation_openstack/index.html

   but observe the following changes to Step #2.
   
   - Do not create the file `group_vars/appformix_controller`.  Instead,
     create the file `group_vars/all` with the following contents.

     For installation option 1a (see above):

        appformix_docker_registry: docker-eng.appformix.juniper.net/
        appformix_license: <path_to_license_file>

     For installation option 1b (see above):

        appformix_docker_images_file: <path_to_appformix_docker_images_file>
        appformix_license: <path_to_license_file>

   - To enable OpenContrail vRouter metrics, add the following
     configuration to `group_vars/all`.

          appformix_plugins:
            - { plugin_info: certified_plugins/contrail_vrouter.json }

### 6. Proceed with the OpenStack Installation instructions.