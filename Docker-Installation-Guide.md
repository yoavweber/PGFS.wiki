# Docker Quick Installation Guide
For properly running this project and its demo, you need docker and its packages installed. This document is explaining how to actually download docker correctly for multiple operating systems. This guide serves as a guide to run our demo.
## Windows and macOS
For Windows and macOS, you need to download the docker desktop-application. Both of these platforms have the easiest form of docker-installation. If you are natively running Windows or macOS, this is by far the easiest setup for docker. All you need to do, is to install the docker desktop-application. This application comes complete with an interactive GUI, as well as CLI-application packed in with the install. The distribution-files for the docker desktop-application can be found on [this page](https://docs.docker.com/get-docker/) in the official docker documentation. If you have this installed, you are set to run docker and its corresponding packages. You can now run our latest docker-compose-file!

## Linux Distributions

The Linux-installation for docker is a little more tricky to set up. This installation-guide assumes you are using a fresh instance of Ubuntu, like you would on an OpenStack-instance. You will need to download five separate packages to be able to run this program. It is suggested you run the described commands in the same order as mentioned in this guide. The packages needed to run the project demo on linux are:
#### docker
Download docker itself by issuing the following commands in your terminal:
```
sudo apt-get update

sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
#### docker engine
Docker-engine is required to modify your docker. It can be installed by issuing these commands:
```
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io

apt-cache madison docker-ce
```
after running the last command, a set of versions should appear (by print). Select the version that fits best for your distribution, and formulate the installation like this:
```
sudo apt-get install docker-ce=<VERSION_STRING> docker-ce-cli=<VERSION_STRING> containerd.io

Where the VERSION_STRING refers to any version that was printed after running "apt-cache madison docker-ce"
as an example, for Ubuntu 20.04 LTS Focal Fossa, the command would look like this for the latest version:

sudo apt-get install docker-ce=5:20.10.6~3-0~ubuntu-focal docker-ce-cli=5:20.10.6~3-0~ubuntu-focal containerd.io
```
#### docker-machine
This application is required, due to the nature of having three separate containers (three instances of Linux) ran at the same time. This application is downloaded by running the following command:
```
base=https://github.com/docker/machine/releases/download/v0.16.0 \
  && curl -L $base/docker-machine-$(uname -s)-$(uname -m) >/tmp/docker-machine \
  && sudo mv /tmp/docker-machine /usr/local/bin/docker-machine \
  && chmod +x /usr/local/bin/docker-machine
```
You can check if it has been installed correctly by running
```
docker-machine version
```

#### virtualbox
Virtualbox is required for the virtualization of the initialized docker-containers. You are most likely are running the program in a remote environment (SSH), running virtualbox (Virtual Machine) within your external, virtually created computer. This is quite an inception-moment. The ways of installing VirtualBox on linux are many, and it's highly dependent on the version of linux you are running. For detail on how you install virtualbox on linux, check out [this](https://www.virtualbox.org/wiki/Linux_Downloads) from Oracle-issued documentation.
If you are having issues with virtualbox and its coherence with docker, check [this](https://github.com/docker/machine/issues/4206) GitHub-issue out. It contains a lot of useful information to ressolve issues that are related to this topic.

#### docker-compose
To be able to run multiple containers consequently, like in our demo, docker-compose is required. It can be installed (after everything else on this list!) by running the following command:
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
The composer needs to be executable, so therefore you need to grant the program executable-priveleges by issuing the following command:
```
sudo chmod +x /usr/local/bin/docker-compose
```
After this has been done, check your install by running:
```
docker-compose version
```
<br>
After installing everything above, and checking each installs validity, you are ready to compose our application-demo on Linux!

## References
[Docker Engine](https://docs.docker.com/engine/install/ubuntu/) <br>
[Docker Machine](https://docs.docker.com/machine/install-machine/) <br>
[Docker Compose](https://docs.docker.com/compose/install/) <br>