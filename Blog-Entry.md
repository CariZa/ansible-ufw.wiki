This is an ansible script automating the setting up of a ufw firewall on ubuntu and debian

https://www.digitalocean.com/community/tutorials/how-to-setup-a-firewall-with-ufw-on-an-ubuntu-and-debian-cloud-server

Using ansible and yml files to automate tasks. In this scenario we are automating server tasks for setting up ufw. 

#### Step 1 Installing services

**Setting up the environment for ansible. **

Make sure that pip is installed and pexpect.

Pip is python's package manager and pexpect allows ansible to run commands and respond to the command line interface should a response be required.

The linux server commands would be:

    > apt-get install python-pip
    > pip install pexpect

Using ansible to automate those commands: 

    - name: Install pip
      apt: name=python-pip state=present
    - name: Install pexpect using pip
      pip: name=pexpect

Running those same commands but in ansible using the ansible modules apt and pip.

**Now you can install ufw**

The linux server command would be:

    > apt-get install python-pip

Using ansible to automate the command: 

    - name: Install ufw
      apt: name=ufw state=present

  