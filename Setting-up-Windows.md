# Obtaining a sane environment

At a minimum, you need git and ssh. Your options are:

1. Install Cygwin. `git` and `openssh` are available through Cygwin
2. Install the official git client for windows, which includes an implementation of `bash` and `ssh` as well as `git`

# Provisioning

Ansible is not supported on Windows.

1. Remove the provisioning line from `Vagrantfile`
2. `vagrant up`
3. install `ansible` within the virtual machine
   1. `sudo apt-get update && sudo apt-get install python2.7-dev python-pip sshpass`
   2. `sudo pip install ansible`
   3. Create `/etc/ansible/hosts` with a single line containing the string `localhost`
   4. `ansible-playbook -k /vagrant/provisioning/playbook.yml`