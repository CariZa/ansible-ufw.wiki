This is an ansible script automating the setting up of a ufw firewall on ubuntu and debian

https://www.digitalocean.com/community/tutorials/how-to-setup-a-firewall-with-ufw-on-an-ubuntu-and-debian-cloud-server

Using ansible and yml files to automate tasks. In this scenario we are automating server tasks for setting up ufw. 

#### Step 1 Installing services

**Setting up the environment for ansible**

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

Making use of the ansible modules apt and pip

**Now you can install ufw**

The linux server command would be:

    > apt-get install python-pip

Using ansible to automate the command: 

    - name: Install ufw
      apt: name=ufw state=present

Making use of the ansible module apt

#### Step 2 Setting up the firewall

Make sure the ufw service is active

The linux command would be 

    > ufw enable 

Then the command line displays a request for a response:

    Command may disrupt existing ssh connections. Proceed with operation (y|n)?

Using ansible to automate the command and response using pexpect: 

    - name: Enable firewall
      expect:
        command: ufw enable
        responses:
          y : "y"

**Important task**

The very first play you want to set up after activating the firewall is allowing ssh connections. 

To do this use the "command" ansible module to run your command.

The linux command would be 

    > ufw allow ssh

Using ansible we automate the command using the ansible "command" module: 

    - name: Allow ssh
      command: ufw allow ssh

Note, if you do not allow ssh access to the server, you will be blocked by the firewall on the next attempt to run the ansible script.

Next step is to make sure the IPV6 setting in the ufw configuration is set to yes. 

In linux you would need to open up the file, and scroll to the line that declares IPV6 and update the value to yes. 

Linux steps:

    > sudo vi /etc/default/ufw
    make sure IPV6=yes

With ansible the step can be automated by running the following lineinfile module:

    - name: Replace with IPV6=yes
      lineinfile:
        dest: /etc/default/ufw
        regexp: ^IPV6=
        line: IPV6=yes

The above task looks for the line containing IPV6= and replaces it with IPV6=yes

Restart the firewall by disabling and enabling it

Linux steps:

    > ufw disable
    > ufw enable

Ansible tasks:

    - name: Disable firewall
      command: ufw disable

    - name: Enable firewall
      expect:
        command: ufw enable
        responses:
          y : "y"


#### Step 3 Adding security 

Add some basic security by blocking incoming connections and allowing outgoing connections

Linux steps:

    > sudo ufw default deny incoming
    > sudo ufw default allow outgoing

Ansible tasks:

    - name: Deny incoming requests
      command: ufw default deny incoming

    - name: Allow outgoing requests
      command: ufw default allow outgoing

#### Final ansible playbook

Your final ansible playbook should look like this:

    ---
    - name: Install pip
      apt: name=python-pip state=present

    - name: Install pexpect using pip
      pip: name=pexpect

    - name: Install ufw
      apt: name=ufw state=present

    - name: Enable firewall
      expect:
        command: ufw enable
        responses:
          y : "y"

    - name: Allow ssh
      # become: yes
      # become_method: sudo
      command: ufw allow ssh

    - name: Replace with IPV6=yes
      lineinfile:
        dest: /etc/default/ufw
        regexp: ^IPV6=
        line: IPV6=yes

    - name: Disable firewall
      # become: yes
      # become_method: sudo
      command: ufw disable

    - name: Enable firewall
      expect:
        command: ufw enable
        responses:
          y : "y"

    - name: Deny incoming requests
      # become: yes
      # become_method: sudo
      command: ufw default deny incoming

    - name: Allow outgoing requests
      # become: yes
      # become_method: sudo
      command: ufw default allow outgoing

