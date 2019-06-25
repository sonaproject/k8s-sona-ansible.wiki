In this guide, you will install Ansible on a Ubuntu Linux 16.04 LTS, and learn some basics of how to use the software for automation purpose.

You must configure the PPA on your system to install the latest version of ansible. To manage the repositories that you install software from various PPA (Personal Package Archives). It allow you to upload Ubuntu source packages to be built and published as an apt repository by Launchpad. Type the following apt-get command or apt command:

```
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install software-properties-common
```

Next add ppa:ansible/ansible to your system’s Software Source:

```
$ sudo apt-add-repository ppa:ansible/ansible
```

Update your repos:
```
$ sudo apt update
```

To install the latest version of ansible, enter:
```
$ sudo apt install ansible
```

Enjoy!