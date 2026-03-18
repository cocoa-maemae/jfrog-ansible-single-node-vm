Ansible project to install JFrog Artifactory Pro on Ubuntu VM.

Structure:
- ansible.cfg
- inventories/hosts.ini
- playbooks/site.yml
- roles/artifactory/

Usage:
1) Edit inventories/hosts.ini and set YOUR_VM_IP and SSH key path.
2) Run:
   ansible-playbook site.yml -i inventories.ini

Variables (override via extra-vars or group_vars):
- artifactory_home (default: /opt/jfrog)
- artifactory_distribution (auto-detected from ansible_lsb.codename, fallback jammy)
- artifactory_version (default: 7.111.11)
- artifactory_install_from_deb (default: false)
