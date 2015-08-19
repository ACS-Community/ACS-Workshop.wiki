This page contains information about the general setup for the course project and the initial setup of the ACS development environment. It assumes that you are working within the standard virtual machine prepared for the course.

# General Setup

## Course virtual machine 
To run the CentOS VirtualBox virtual machine (64 bits) containing the ACS release 2014.6 you'll need the latest version of VirtualBox (linux, windows). To reduce the load on the host machine, you may choose to run at user level 3 (no graphical environment). In this case, your host environment should be able to open an xterm and ssh connections to the guest OS.

The machine can be downloaded from [here]( http://csrg.inf.utfsm.cl/~jantogni/centos.ova)

NOTE: Latest version of VirtualBox in Windows 8.1 rendered the machine internet-less. We switched to VM-Ware (please ignore any mention to VirtualBox in this document)
NOTE2: It seems that VM with less than 4 GB of RAM triggers a bug in ACS. If during the `acsStart` command, logging service fails to start, this can be fixed by removing the `-SourceThreads 1` option in file `/alma/ACS-2014.6/ACSSW/config/svc/defaultNotify.svc.conf`

### Network

The network is configured to assign a fixed IP address to each virtual machine.

Instructions to change the hostname of your virtual machine can be found in this [article](http://www.rackspace.com/knowledge_center/article/centos-hostname-change). To facilitate name resolution, edit as root the `/etc/hosts` file in your virtual machine, including an entry for each virtual machine used during the course:

~~~
# virtual machine <vm_name>
192.168.0.XXX   <vm_name>.<domain> <vm_name>
~~~

### `alma` unix group

An `alma` unix group with GID 335 should be created in your environment. This is strictly speaking just a convention, but since many scripts may make reference to this group, having it may make life simpler. If you don't have it, simple add it using the `groupadd` command:

~~~
root:> groupadd -g 335 alma
~~~

### Users 
The following unix users will be used in the course during the development. In case more than one teams exists per component, suffix the name with the number of the group:
* `its`: for integration
* `teamt`: telescope development
* `teami`: instrument development
* `teams`: scheduler development
* `teamd1`: database development
* `teamd2`: database development

Add them to your machine using the `useradd` command:

~~~
root:> useradd -g alma <user>
~~~

## Before you begin

1. Check that your machine is booting correctly and getting a fixed IP address
1. Check that `acs-dev` account exits and that you can login to it
1. Check that the `/alma/ACS-2014.2/` directory exists and is populated
1. Check that your development account is using a bash shell
 * Simply run `echo $SHELL` and check that the output reads `/bin/bash`
1. Create the course users in your virtual machine. 
 * Use the same UIDs across the virtual machines to make the global configuration consistent

## Group Exercise #1: Setting up an ACS work environment

### Setting up the ACS environment variables

1. Login as the main user assign to your machine (f.i. `teamt`)
1. Create a `.acs` directory

~~~
[user@host]$ cp -r /alma/ACS-2014.2/ACSSW/config/.acs $HOME
~~~

1. Source the ACS bash profile
 * add the following lines to your `$HOME/.bashrc` file

~~~bash
export INTROOT=$HOME/introot
source .acs/.bash_profile.acs
~~~

1. Logout and login your account and open a terminal (`xterm`, `gnome terminal`, `konsole`, etc). The prompt should read

~~~
vm64 teami:~ 1 >
~~~

### Starting/stopping ACS services and running the tools

1. Start the ACS Command Center typing `acscommandcenter ` at the command line
1. Start ACS services and manager pressing the start button on the GUI. Alternatively, type `acsStart` at the command line
1. Start containers. ACS default demo containers are named:
 * `bilboContainer` (C++)
 * `frodoContainer` (Java)
 * `aragornContainer` (Python)
1. You can use the ACS Command Center or alternatively the following command lines:

~~~
user> acsStartContainer -<lang> <name>
user> acsStopContainer <name>
~~~

where <lang> is `cpp`, `java` or `py`.

1. Start the tools from the Tools menu. Object Explorer and Logging Client in particular. Alternatively you can start the tools from the command line with the following commands: `objexp`, `jlog`
1. Activate and deactivate ACS components from the object explorer
1. Stop ACS and all running containers by pressing the stop button on the GUI or using the command `acsStop`

## Group Exercise #2: Setting up a development environment

### Setting up the your local git repository

Git is used as the source code repository. Below are the elementary working commands. A more complete git commands reference is [here](http://git-scm.com/book/en/v2/Getting-Started-Git-Basics). Before you start you need to define your git user name (same as development account) and e-mail:

~~~
user> git config --global user.name $USER
user> git config --global user.email $USER@$HOSTNAME
~~~

### Cloning the course repository

There is a central git repository at the integration server. You will clone that repository and do all further changes locally by issuing:

~~~
user> git clone acs-dev@10.22.47.21:/home/acs-dev/acs-ws-2015
~~~

### Pulling from the repository to get updates

You can get the latests updates for your local repository from the central server:
~~~
user> git pull
~~~

### Pushing to the repository to provide your updates

To commit changes to your local repository:

~~~
user> git add [changed files]
user> git commit
~~~

And to push your changes back to the central server (and make them available to others):

~~~
user> git push
~~~

If you are not sure you can always check the change status:

~~~
user> git status
~~~

### Setting up your `INTROOT` area

Create an integration root area for your personal account (INTROOT) by issuing the following commands:

~~~
user> rm –rf $INTROOT
user> getTemplateForDirectory INTROOT $INTROOT
~~~

### Setting up your your first software module

Documentation about tools and module structure: [ALMA Software Development Tools and Integration Procedures](https://ictwiki.alma.cl/twiki/pub/ZLegacy/ITS/DesignReviews/COMP-70.80.00.00-002-P-GEN.pdf).

Create a new module using the getTemplate command:

~~~
user> cd ~/<local repository>
user> getTemplate
~~~

and navigate the text menu as follows:
* `directoryStructure -> create WS_MODROOT area  ->  <module_name>`

Inside the ICD module, run the makefile to compile the IDL files and generate all stubs and skeletons.

~~~
user> cd ~/<local repository>/ICD/src; 
user> make clean all install 
user> cd ˜/<local repository>/<module name>/src
user> make clean all install 
~~~

## Group Exercise #3: OSTM Development

### First Day

The task for the first day is to implement a first empty component in either language you chose that compiles correctly, setting up the CDB and run a manual test using `objexp`. Progress will be measured as follows:
* 30% Component code successfully compiling
* 60% Test CDB configured and ability to use the object explorer to activate/deactivate the component
* 100% Use object explorer to activate/deactivate to the component 


### Second Day

The tasks for the second day are to create a first automatic component test, a first system commit, running the test against an integrated test CDB, and incrementally adding functionality. The progress will be measured periodically against the following metric:
* 30% First integration with at least manual tests
* 60% Core per-component functionality ready
* 100% Run of integrated system at the end of the day

## Group Exercise #4: OSTM Integration

### Third Day

The task for the third day is to add errors and logging to each component and fully integrate the system to run an automatic observation. Progress metrics are:
* 30% Logging and Error handling coding
* 60% Integrated test before lunch, identifying critical path
* 100% Successful end-to-end automatic observation