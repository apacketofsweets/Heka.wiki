Heka runs without much configuration providing sshd, Python 2.7 and Paramiko is installed. 

## SSH key setup

Before being run, SSH keys will need to be generated and saved in the folder that Heka is located on your system. The easiest way to do this would be:

1. `cd /path/to/hekafolder/`

2. `ssh-keygen -t rsa -f server.key`

Heka looks expects you to have _server.key_ and _server.pub_ SSH keys in the folder its located in. By default, that ssh-keygen will name the public key _server.key.pub_ so to keep things simple it'll be a good idea to rename it:

3. `mv server.key.pub server.pub`

## Running the script

When run it will prompt you to specify a port you want the SSH to run on. This will have to be a port your system isn't already using and that you have access to use.

That's pretty much it. All SSH login attempts received will output received username and password combinations to the screen as well as a log file named _heka-logins.log_ that will be saved in the folder you ran the script from, so the Heka folder in most cases providing you use _cd_ to move into that folder before running it. 

The Heka sshd server will output sshd log output to _heka-ssh.log_, this will generally only be required for troubleshooting.