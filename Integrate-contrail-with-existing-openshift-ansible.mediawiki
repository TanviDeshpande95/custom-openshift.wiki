This document is a guideline to integrate contrail related components within existing openshift-ansible

Pre-requisites:

Disclaimer1 : This document is validated for OSE3.9 and will not work for other OSE version. Please contact the author incase you need support for other OSE versions

Disclaimer2: > This is document enlist steps for fresh deployments of OSE3.9 with contrail.

Disclaimer3: This document is validated for Ansible version ansible 2.6.4 and python version=2.7.5

Disclaimer4: This document assumes that you have openshift-ansible-3.9 installed on your system.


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


   