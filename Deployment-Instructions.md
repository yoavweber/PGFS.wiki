## General Infomation
- This wiki-page is meant for development purposes, and contains info about how a developer would deploy and set up a private IPFS-network. This information will be redundant in the end, as the program will be initiated with right variables through code. This is just a helping hand for initializing IPFS/PGFS on a developers computer
- This file is made before program is finished and dockerized.

IPFS-related ports
```
4001 – Communication with other nodes
5001 – API server
8080 – Gateway server
```

# Linux (Ubuntu)
### Step 1: Install Golang using only CLI: <br>
Run the following commands to install the latest (as per 27.04.2021) version of Golang:
```
cd ~
curl -O https://dl.google.com/go/go1.16.3.linux-amd64.tar.gz
sha256sum go1.16.3.linux-amd64.tar.gz
```
Unzip the installation:
```
tar xvf go1.16.3.linux-amd64.tar.gz
sudo chown -R root:root ./go
sudo mv go /usr/local
```
Then, edit the profile-file:
```
sudo nano ~/.profile
```
Append the following to the bottom of the ".profile"-file and save it 
<br>(<some directory> is referring to where the GOPATH should be for the installation):
```
export GOPATH=$HOME/<some directory>
export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin
```
After adding this to the file, and saving, golang should be successfully installed!<br>
To make sure golang is installed and set up correctly, try running this command:
```
go version
```
you should get a return value of "go version go1.16.3 linux/amd64".
<br> Now, golang should be set up properly, and we are ready for the next step.

### Step 2: Install IPFS

```
wget https://dist.ipfs.io/go-ipfs/v0.4.18/go-ipfs_v0.4.18_linux-amd64.tar.gz
tar xvfz go-ipfs_v0.4.18_linux-amd64.tar.gz
sudo mv go ipfs/ipfs /usr/local/bin/ipfs
ipfs init
ipfs version
```
IPFS should now be initialized on your computer!

### Step 3: Creating a private network
For this project you can initiate the swarm-key by:
```
touch $HOME/.ipfs/swarm.key
nano swarm.key
```
and copying the following into the "swarm.key"-file:
```
/key/swarm/psk/1.0.0/
/base16/
36152e9b22baece435199c08398cb13b500d07db00cfd1fabb3fddcde211f632
```
Save the file, and return $HOME. The swarm key should now be set up correctly. <br> <br>
If you want to initiate in generating your own swarm-key: 
```
sudo apt-get install git
go get -u github.com/Kubuxu/go-ipfs-swarm-key-gen/ipfs-swarm-key-gen
./go/bin/ipfs-swarm-key-gen > ~/.ipfs/swarm.key
```
This key is then used to share with all the homies that are going to be in the network.

### Step 4: Bootstrapping
Continuing on, you will need to remove all bootstrap-nodes connected to the newly initiated IPFS-network. Adding your own bootstrap node allows for the network to be private. This can be done by issuing the following command:
```
ipfs bootstrap rm --all
```
Check if all bootstraps are gone with 
```
ipfs config show
```
The bootstrap-variable in the displayed list should show "null". <br>
From here, you need to add your own node to your bootstrap, as well as others that are going to be in the network. Run the following command:
```
ipfs id
```
and within the "Addresses"-variable, you should find an address that looks something like <br>
"/ip4/{your IP address}/tcp/4001/ipfs/{peer identity hash}". Input this value into the following code to add yourself as a bootstrap:
```
ipfs bootstrap add /ip4/<your IP address>/tcp/4001/ipfs/<peer identity hash>
```
In the case of the project main bootstrap, this is what it looks like:
```
/ip4/10.212.137.178/tcp/4001/ipfs/12D3KooWDHfFVgZqgRBQRDkYVm9hV8KE6EiaDLTgobHWYn7M62tq
```
After adding your own bootstrap, and the main bootstrap, you should be good to go!

### Step 5: Running the network
The way this program is ran, is through daimon within screen. It is done like this:
```
screen -S PGFSdaemon
 
* NEW SCREEN SHOULD OPEN *

ipfs daemon

* WHEN THE DAEMON IS RUNNING, CLICK CONTROL+A+D TO DETACH SCREEN AND HAVE DAEMON RUN IN THE BACKGROUND *
```
You have now got a working local IPFS node! You are free to upload, download, view and everything associated with IPFS for all your peers. To see who is your peers, type in:
```
ipfs swarm peers
```
*NOTE: At this stage of progress, the main bootstrap node is not set up as a DHT server!*

# OpenStack
- Follow this tutorial to learn how to utilize and set up an NTNU-OpenStack Instance: https://www.ntnu.no/wiki/display/skyhigh/Using+the+webinterface
- <b>Important!</b> In addition to all information provided in the tutorial located at ntnu.no/wiki, remember to add the following security groups to make sure the instance is going to behave as expected:
```
SSH
HTTP
ALL ICMP
CUSTOM TCP - PORT 4001
```