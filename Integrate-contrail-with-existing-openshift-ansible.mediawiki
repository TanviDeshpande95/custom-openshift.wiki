This document is a guideline to integrate contrail related components within existing openshift-ansible

Pre-requisites:

Disclaimer1 : This document is validated for OSE3.9 and will not work for other OSE version. Please contact the author incase you need support for other OSE versions

Disclaimer2: > This is document enlist steps for fresh deployments of OSE3.9 with contrail.

Disclaimer3: This document is validated for Ansible version ansible 2.6.4 and python version=2.7.5

Disclaimer4: This document assumes that you have openshift-ansible installed on your system. To install openshift-ansible, it is available here: `https://github.com/openshift/openshift-ansible.git -b release-3.9`


Now, follow these steps to integrate contrail with your existing openshift-ansible.

1. Move your existing openshift-ansible to /home
   > mv /<your openshift-ansible> /home
   For example, if openshift-ansible is in /root 
   > mv /root/openshift-ansible /home

2. Go the /home directory and clone custom-openshift here:
   > cd /home
   > git clone https://github.com/TanviDeshpande95/custom-openshift.git

3. Navigate to the folder containing the playbooks
   > cd custom-openshift/ose/playbooks/

4. Run the ansible playbook
  > ansible-playbook integrate.yaml

5. When prompted to enter directory, enter this:
  >  Enter path to your openshift-ansible: /home/openshift-ansible 
  >  Enter path to place openshift-ansible-contrail: /tmp/contrail ( This can be customized)

6. The ansible playbook does the following things:
   * Copies the contrail_master and contrail_node roles folder to your openshift-ansible roles folder.
   * Adds a patch of code to openshift-ansible/playbooks/openshift-master/private/config.yml to ensure   
     contrail_master gets executed.
   * Similarly, adds some config to openshift-ansible/playbooks/openshift-node/private/additional_config.yml for 
     contrail_node
   * Updates the ose-intall (Openshift Inventory to include contrail Parameters for installation)

7. Update the ose-pre-requisite file (Add all the contrail pre-req to the ose-prerequisite file) 
   
   **This step needs to be done manually.**

> ---
> - hosts: localhost
>   tasks:
>   - name: check ansible version for ansible == 2.5.2
>     assert:
>         that:
>             - ansible_version.major == 2
>             - ansible_version.minor == 5
>             - ansible_version.revision == 2
>         msg: "You must install Ansible 2.5.2 to continue"

> - hosts: OSEv3
>   tasks:
>   - name: Install base packages
>     yum: name="{{ item }}" state=present
>     with_items:
>     - wget
>     - net-tools
>     - bind-utils
>     - iptables-services
>     - bridge-utils
>     - bash-completion
>     - git
>     - python-pip
>     - kexec-tools
>     - sos
>     - psacct
>     - ntp

>   - name: Install Openshift Enterprise package
>     yum: name="{{ item }}" state=present
>     with_items:
>     - atomic-openshift-docker-excluder
>     when:
>     - deployment_type == "openshift-enterprise"

>   - name: Install docker-py
>     command: pip install docker-py
>     when:
>     - deployment_type == "openshift-enterprise"

>   - fail:
>       msg: "Need a higher version of docker"
>     when:
>         - docker_version is defined
>         - "{{ docker_version is version('1.13.1', '<') }}"

>   - name: install docker
>     yum:
>       name: "docker-{{ docker_version | default('1.13.1')}}"
>       state: installed

>   - name: Enable Docker Service
>     service: name=docker enabled=yes

>   - name: Start Docker Service
>     service: name=docker state=started

>   - name: Start Ntp Service
>     service: name=ntpd state=started> 
