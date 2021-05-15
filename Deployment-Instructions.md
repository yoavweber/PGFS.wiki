## General Infomation
- This page is now deprecated. This process is now completely dockerized within each node-container.
- This wiki-page is meant for development purposes, and contains info about how a developer would deploy and set up a private IPFS-network. This is included based on major parts of the project surrounded itself in familiarizing with IPFS. This is a part of the research-process in relation to this project! This information is now redundant, as the program is now initiated with right variables and setup through code, in combination with docker. This wiki-pages serves as a helping hand for initializing a fresh IPFS private network, from scratch on a developers computer.
- This file is created before program is finished and dockerized.
  <br><b>This wiki-page exists for project development- and documentation-purposes.</b>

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
<br>("some directory" is referring to where the GOPATH should be for the installation. an example could be "/work", "/school", etc.):
```
export GOPATH=$HOME/<some directory>
export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin
```
After adding this to the file, and saving, you need to update your source to match your profile. This is done using:
```
source ~/.profile
```
Golang should now be successfully installed!<br>
To make sure golang is installed and set up correctly, try running this command:
```
go version
```
you should get a return value of "go version go1.16.3 linux/amd64".
<br> Now, golang should be set up properly, and we are ready for the next step.

### Step 2: Install IPFS

Run the following commands in Terminal:
```
wget https://dist.ipfs.io/go-ipfs/v0.8.0/go-ipfs_v0.8.0_linux-amd64.tar.gz
tar xvfz go-ipfs_v0.8.0_linux-amd64.tar.gz
cd go-ipfs
sudo bash install.sh
ipfs init
ipfs version
```
IPFS should now be initialized on your computer!

### Step 3: Creating a private network
For this specific project, you can initiate the swarm-key by creating a new swarm.key file directly in terminal by running the following commands:
```
touch $HOME/.ipfs/swarm.key
nano swarm.key
```
copy the following into the "swarm.key"-file from the nano-window you just opened:
```
/key/swarm/psk/1.0.0/
/base16/
36152e9b22baece435199c08398cb13b500d07db00cfd1fabb3fddcde211f632
```
Save the file, and return $HOME. The swarm key should now be set up correctly. <br> <br>
If you want to initiate in generating your own swarm-key, a key-generator must be installed. Follow these commands: 
```
sudo apt-get install git
go get -u github.com/Kubuxu/go-ipfs-swarm-key-gen/ipfs-swarm-key-gen
./go/bin/ipfs-swarm-key-gen > ~/.ipfs/swarm.key
```
This will install the key-generator, and create a new, valid swarm.key.
This key is then used to share with all the people that are going to be in your network. If you seek to develop a private network of your own using the PGFS-code, without being connected to the NTNU-network, a new swarm.key must be generated and saved within your forked code. This new swarm.key-file must be the only swarm-key (delete the old one). Having two swarm-keys would render the program to a non-working state.

### Step 4: Bootstrapping
Continuing on, you will need to remove all bootstrap-nodes connected to the newly initiated IPFS-network. Adding your own bootstrap node(s) allows for the network to be private and controlled. This can be done by issuing the following command:
```
ipfs bootstrap rm --all
```
Check if all bootstraps are gone with:
```
ipfs config show
```
The bootstrap-variable in the displayed configuration-file should show "null". <br>
From here, you need to add your own node to your bootstrap, as well as others that are going to be in the network. One server-node as bootstrap for all connected nodes is sufficient, and it is also what we use for this project. Run the following command:
```
ipfs id
```
and within the "Addresses"-variable, you should find an address that looks something like <br>
"/ip4/{your IP address}/tcp/4001/ipfs/{peer identity hash}". Input this value into the following code to add yourself as a bootstrap:
```
ipfs bootstrap add /ip4/<your IP address>/tcp/4001/ipfs/<peer identity hash>
```
In the case of the project main bootstrap deployed to an OpenStack Ubuntu-instance (used for testing remote functionality), this is what it looks like:
```
ipfs bootstrap add /ip4/10.212.139.99/tcp/4001/ipfs/12D3KooWJ9Rc8fUUkjSmCm1yUibKuB6uXyNAn47MJF1ZbbT27frP
```
This bootstrap (server-node) is deployed on OpenStack within the NTNU-network. <br> At this stage, the PGFS-program works internally within NTNU-networks. If you want to use the PGFS-code for yourself, please make your own server-node, and set this as bootstrap for all connected nodes (including yourself (server-node))!
After adding your own bootstrap, or the main project-bootstrap, you should be good to go!

### Step 5: Running the network
First, to run the program, you should force IPFS to be private. This is done by running the command:
```
export LIBP2P_FORCE_PNET=1
```
The way this program is ran, is through daemon with screen. It is done like this:
```
screen -S PGFSdaemon
 
* NEW SCREEN SHOULD OPEN *

ipfs daemon

* WHEN THE DAEMON IS RUNNING, CLICK CONTROL+A+D TO DETACH SCREEN AND HAVE DAEMON RUN IN THE BACKGROUND *
```
You have now got a working local IPFS/PGFS node! You are free to upload, download, view and anything else associated with IPFS, for all your peers. To see who is your peers, run the command:
```
ipfs swarm peers
```

# OpenStack / Server Node
- Follow this tutorial to learn how to utilize and set up an NTNU-OpenStack Instance: https://www.ntnu.no/wiki/display/skyhigh/Using+the+webinterface
- <b>Important!</b> In addition to all information provided in the tutorial located at ntnu.no/wiki, remember to add the following security groups to make sure the instance is going to behave as expected:
```
SSH
HTTP
ALL ICMP
CUSTOM TCP - PORT 4001
```
- Deploy an IPFS/PGFS-node in your Linux-installation (follow aforementioned instructions), but before running the daemon (Step #5), run the command (IF RUNNING ON LOCAL/UNIVERSITY NETWORK):
```
ipfs config profile apply 'local-discovery'
```
and if you seek to deploy a server-node on a public network, run this commands instead:
```
ipfs config profile apply 'server'
```