# Docker Quick Installation Guide
For properly running this project, you need docker and its packages installed. This document is explaining how to actually download docker correctly for multiple operating systems. This guide serves as a guide to run our demo.
## Windows and macOS
For Windows and macOS, you need to download the docker desktop-application. Both of these platforms have the easiest form of docker-installation. This application comes complete with an interactive GUI, as well as CLI-application packed in with the install. The distribution-files for the docker desktop-application is to be found on [this page](https://docs.docker.com/get-docker/) in the official docker documentation. If you have this installed, you are set to run docker and its corresponding packages. You can now run our latest docker-compose-file!

## Linux Distributions

The Linux-installation for docker is a little more tricky. This installation guide assumes you are using a fresh instance of Ubuntu, like you would on an OpenStack-instance. You will need to download five separate packages to be able to run this program. The packages being:
#### docker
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
```
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io

apt-cache madison docker-ce
```
after running the last command, a set of versions should appear. Select the version that fits best for your distribution, and formulate the installation like this:
```
sudo apt-get install docker-ce=<VERSION_STRING> docker-ce-cli=<VERSION_STRING> containerd.io

Where the VERSION_STRING refers to any version that was printed after running "apt-cache madison docker-ce"
as an example, for Ubuntu 20.04 LTS Focal Fossa, the command would look like this for the latest version:

sudo apt-get install docker-ce=5:20.10.6~3-0~ubuntu-focal docker-ce-cli=5:20.10.6~3-0~ubuntu-focal containerd.io
```
#### docker-machine
*INFO ON DOCKER MACHINE GOES HERE*

#### virtualbox
*INFO ON VIRTUALBOX GOES HERE* 

#### docker-compose
*INFO ON DOCKER COMPOSE GOES HERE*
<br> <br>
After installing everything above, you are ready to compose our application-demo on Linux