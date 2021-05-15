# PGFS Project Report
## Introduction
For the spring semester of PROG2005 - Cloud Technologies, we were tasked with issuing and solving problems within the realm of Cloud Technologies as a project. The group chose a topic that is forward-thinking, and most probably, in 10 years, will be a part of your daily life. IPFS is a protocol which aims to decentralize file sharing. Decentralization is a crucial step we must take to make sure the internet stays private and accessible for everyone. <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
Keeping with the theme of decentralization, the group wanted to create a new application for a specific group that worked in a completely decentralized way. That way, we could create a new, future-proof, program that does not rely on third-parties or big corporations. Decentralization is about collaboration, and the networks built upon the prospect of this topic, grow with its users. <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; We set out to expand our knowledge and explore decentralization with IPFS (InterPlanetary File System), developing an application which utilizes this protocol. This project report serves as documentation of how the project was executed. It is a demonstration of our grasp within this new concept, and how we utilized these technologies and concepts to develop an OpenSource-ready, completely decentralized program.

## IPFS
IPFS is a distributed system for storing and accessing files, websites, applications, and data. In today's internet, content is stored in servers, and in order to ask for this content, we need to provide the content location to the browser. This is called location addressing. IPFS works in a different way, it is content-based addressing, meaning the user would ask for the file, and the network would know how to retrieve it. Instead of asking one server for a file, IPFS asks a lot of different nodes in the network who has the file.

The decentralized aspect of IPFS has a few major advantages:

1. **Supports resilient internet**: On today's internet, If your server crashes, the content is lost. In the IPFS network, as long as one node in the network would have the content, it would be available for other nodes.
2. **Makes it harder to censor content**: Because files on IPFS can come from many places, it's harder for anyone (whether they're states, corporations, or someone else) to block things.
3. **Can speed up the web when you're far away or disconnected**: If you can retrieve a file from someone nearby instead of hundreds or thousands of miles away, you can often get it faster. This is especially valuable if your community is networked locally but doesn't have a good connection to the wider internet.


### IPFS components

#### Content addressing
Every piece of content that uses the IPFS protocol has a content identifier or CID, that is its hash. The hash is unique to the content that it came from, even though it may look short compared to the original content. 

#### Libp2p
A modular system of protocols, specifications, and libraries that enable the development of peer-to-peer network applications. A peer-to-peer network is one in which the peers communicate with each other directly an equal participants. 
This is in direct contrast to the traditional client-server model, where a privileged central server may provide services to many client programs on the network. These client programs usually do not communicate with each other; they communicate only with the central server.

#### Distributed Hash Tables (DHT)
A hash table is a data structure that stores information as key/value pairs. In distributed hash tables (DHT) the data is spread across a network of computers, and efficiently coordinated to enable efficient access and lookup between nodes. 
The main advantages of DHTs are decentralization, fault tolerance, and scalability. Nodes do not require central coordination, the system can function reliably even when nodes fail or leave the network, and DHTs can scale to accommodate millions of nodes.

#### Block Exchange
The file-sharing system Bittorrent is able to successfully coordinate the transfer of data between millions of nodes by relying on an innovative data exchange protocol, however, it is limited to the torrent ecosystem. IPFS implements a generalized version of this protocol called BitSwap, which operates as a marketplace for any type of data.

#### Merkle DAG
A Merkle DAG is a blend of a Merkle Tree and a Directed Acyclic Graph (DAG).
* Merkle tree: A tree in which every leaf node is labeled with the cryptographic hash of a data block, and every non-leaf node is labeled with the cryptographic hash of the labels of its child nodes. Merkle trees ensure that data blocks exchanged on p2p networks are correct, undamaged, and unaltered. This verification is done by organizing data blocks using cryptographic hash functions.
* DAG: A directed graph with no directed cycles. There is no path in the graph to get back to that initial vertex, a simple example of a DAG is a family tree.

A Merkle DAG is basically a data structure where hashes are used to reference data blocks and objects in a DAG. This creates several useful features: all content on IPFS can be uniquely identified since each data block has a unique hash.

## Development
### Original Project Plan
The project idea consisted mainly of interrogating new technologies related to Cloud Technologies. Taking inspiration from a brief introduction in a lecture, IPFS was a topic that interested us greatly. The project seemed like a golden opportunity to explore more about this new type of technology. Learning about the IPFS-protocol and its functionality, as well as the decentralization-aspect of it, stood as a pillar for this project. The main plan consisted of three steps:
1. IPFS - Getting to know the protocol and its functionality
2. IPFS - Familiarizing us selves with, and interrogating, the go-implementation of IPFS. In addition, finding out how we could customize it for desired functionality.
3. The Project Task Pitch - Developing an OpenSource, completely decentralized, application based on a forked, specialized version of IPFS and its libraries. The application will be used for sharing files between paragliders in a completely decentralized way. The idea of decentralization is forward-thinking, as we believe the future of the internet, and thus file-sharing, will be condoned in a decentralized manner on a much larger scale in the future. IPFS and its protocols serve as a decentralized way of sharing files. This application-idea is inspired and pitched by Mariusz Nowostawski at NTNU Gjøvik, who also mentored and supported us.
### What went well
The group has had an incredible amount of learning-experience from working with an entirely foreign prospect for our project. The learning-curve has been steep, yet enriching. The program serves as a "proof of concept" at this stage, but what has been developed has been thoroughly thought through and tested. This project does not center itself around the program itself, but rather the learning-experience of using new technologies within the realm of Cloud Technologies. We also have developed a sense of understanding of how to further develop this project in the future. This is something we, as a team, intend on doing. Contributing to a self-created OpenSource project is an idea that excites us greatly. <br>
The technologies used for the program, have all been thoroughly considered. The technologies themselves have been crucial to the development of the project. We have condoned the following work related to the required technologies for the project:
* OpenStack Deployment: Successfully deployed a working instance of the program on a PGFS-node within the NTNU OpenStack-network. Communication between local PGFS-nodes and the cloud-based server-PGFS-node is working perfectly. We have also tested the docker-compose-file for the project, which also works great (after installing docker+compose) on the server.
* Docker: Completely dockerized the "proof-of-concept"-program by utilizing docker-compose with 3 separate docker-containers. One container acting as a server-node, while the two others act as clients. These containers can also act as completely self-standing nodes. The docker-compose is essentially running three different instances of the program, and doing different things, in a single environment.
* Foreign Technologies: We have learned about IPFS, as well as its go-implementation, on a deep level. Finding out how the protocol actually works. We have used this knowledge to understand IPFS to its fullest, so it could be used to develop an application.
### What didn't go as expected
Getting to know IPFS on a technical level was both challenging and rewarding, and it was way more time-consuming than first estimated. The application serves as a "proof of concept" at this stage of development. The time-usage within the proposed timeframe of the project mainly consisted of the team familiarizing themselves with IPFS and its various functions. This led to the development of the program itself to slow down, as developing a program that utilized IPFS required a deep-level understanding of how the protocol actually works. This is one of the main constraints for this project, time. <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
Another aspect of which we had troubles, were platform-related. The group is a diverse set of developers, as far as preferred OS goes. The three group members all develop on different platforms, one on Linux, one on Windows and one on macOS. The platform-deviation has caused some trouble with IPFS, especially in the first phase of the project (learning about IPFS). As IPFS is primarily built to work on UNIX-based operating systems, the Windows-developer had issues with finding information on IPFS-related development on their platform. This meant that if the developer got stuck on something related to IPFS, it was almost impossible to find any information, or fix, on the issue. This, again, plays into the common theme of constraint for the project, time. The Windows-user eventually had to migrate over to Linux-based solutions, primarily utilizing WSL and Virtual Machine, to be able to understand and use IPFS properly. The macOS-developer faced no major issues in macOS, but quickly moved to an OpenStack-instance, with Ubuntu installed, due to the convenience-factor of most IPFS-documentation being presented in a Linux-based format. Most, if not all, information, including troubleshooting, regarding IPFS is surrounded around Linux. Most work on this project has therefore been condoned in Linux.
### The learning outcome
The learning outcome for this project has been immense. Getting to know entirely new concepts relevant to cloud technologies has been a positive source of learning. Working with IPFS and its libraries, and getting to understand them on a deeper level has served as a realistic approach to develop and utilize foreign concepts and protocols within cloud technologies. Early-on, we knew of the importance of having everything program-related dockerized. That way, we could easily initialize our application, without having to install anything extra for it to work properly. Learning about docker, as well as docker-compose, has opened our eyes to the convenience of actually using docker for pain-free deployment. <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
In the time we spent on getting to know IPFS, as well as its go-implementation, we learned a lot about how concepts like decentralization, and peer-to-peer communication, is implemented in IPFS. We also spent a lot of time understanding how each node within an IPFS-based network actually communicates and interacts with each other. All group members have participated in testing, and familiarizing themselves, how node interaction works within IPFS. It has been complicated, but we now feel we all have a firm grasp on concepts related to IPFS. We are prepared to continue working on this program in the future.
<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
We also had the experience of change for the first time, to modify and change an open-source project. It required us to dive deep into the code, and retrace the relevant functions we needed to modify. Using the forked repository as an API was also a challenge, and we spent quite some time trying to understand how to do so. We all felt that working on this project gave us a lot of experience with open-source, which we would use in the future to contribute and create ours own open source project. <br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 
Working on a premature project(IPFS is still not in version 1.0) was also a valuable learning experience. A lot of the information we needed could not be found in the documentation, and sometimes the API documentation was lacking. This forced us to look for information in the community forum, IRC channel, GitHub issues, or if none of those were helpful, actively asking for help from the community was the only way tp resolve these issues. We wrote in the IRC-channel and posted questions to the developers of IPFS directly in the community forum, in hopes of resolving issues, yet to no avail. This also served as a positive learning experience.

### Total work hours
For this project, a high focus on collaboration has been prioritized. For every week of the project period, the group has had 6-12 hours of collaborative work (usually 2-3 sessions per week). The sessions have mostly happened physically (on campus) and each session usually has had a specific purpose (some sprints, some commune problem solving). In addition to these teamwork-sessions, we also split some work to work on an individual basis. This decision was made to increase the learning-outcome per individual group member for the project. The total time spent on the project for each group member, including individual work, averages at 15 hours per week. Working with this project for five weeks, makes the total amount of hours spent per group member on the entirety of this project 75 hours.

## Implementation

### Forked go-ipfs
Since our private IPFS network had different requirements from the original IPFS network, we needed to modify the IPFS implementation.
To do so, we [forked](https://github.com/yoavweber/go-pgfs) the go-implementation of the IPFS-repository.

#### go-pgfs file format restriction
Since our network should only allow the `.igc` files and directory, we restricted the network to only allow the upload of this type of file, or directories containing those files.
To do so, we started to investigate the IPFS source code. We found that IPFS source code has a directory in which all of the [API functions are written](https://github.com/ipfs/go-ipfs/tree/master/core/coreapi). We found the add command which adds a chosen file to the file system, and restricted it to allow only `.igc` files.

#### go-pgfs search function
Another part crucial to accomplish the task was to implement a search on our private IPFS network. We did not manage to do so. A detailed explanation of the working process and the future steps needed to implement this feature can be found in the [Search Implementation Report](https://github.com/yoavweber/PGFS/wiki/Implementing-Search) in the wiki.

### Dependencies

#### Go

The project is written in the Golang (Go) programming language, and as a result requires golang to be installed on the computer to run it via code and $GOPATH to be defined in configurations.

#### IPFS

IPFS is the backbone of this project. The IPFS protocol allows us to create decentralized networks of file systems. We use the Go implementation called go-ipfs, found at [go-ipfs](https://github.com/ipfs/go-ipfs). We also utilize a specialized version of this repository. This can be found at [go-pgfs](https://github.com/yoavweber/go-pgfs) , where all dependencies from the original library of go-ipfs are kept. With go-ipfs we can access the functionalities of IPFS such as; node creation, content sending &amp; receiving, peer communication, etc. just as through the CLI. With go-pgfs we are able to limit the file transfer to a specialized file-format.

#### IGC parser (to be implemented)

To display IGC files in a human readable format and write metadata used in searching (TBI), the project uses an IGC file parser called go-igc found at [go-igc](https://github.com/igcfs/go-igc).

### Structure

#### Files

The project contains all the necessary files including the main.go, go.sum, go.mod, .gitignores, dockerfiles &amp; readme.md files. The main is split into 3 separate classes, each with its own folder and dockerfile. This is for the purposes of demonstration, which is discussed in more details below.

#### Functions

Helper functions are found within the folders of the project, each containing functions allowing for node &amp; repo creation, file uploading &amp; receiving as well as connecting to peers &amp; network communication.

#### Global

The folder called &quot;global&quot; contains various variables, including global ones and ones used for demo. The swarm key used to connect to the private network can also be found in this folder.

#### Local repository

If a node started by running main.go does not have a repo initialized, one is initialized at the global RepoPath. This is a standard .ipfs repository with a swarm.key copied over from the &quot;global&quot; folder.

### Demo

The purpose of the demo is to demonstrate the communication of IPFS nodes on the same private network, using a forked version of go-ipfs called [go-pgfs]([https://github.com/yoavweber/go-pgfs](https://github.com/yoavweber/go-pgfs)). This demo consists of a composed docker instance with 3 containers. One acting as the &quot;server&quot; or bootstrap, another as a file &quot;sender&quot;, or rather host, referencing the file, and a &quot;receiver&quot; node to act as the file query recipient. The demo showcases the changes in the go-pgfs repository, as well as demonstrating file sharing and how inbound and outbound connections are established to achieve this. The structure of the network looks like this upon runtime:

![ClassRelationDiagram](https://user-images.githubusercontent.com/60131869/118241204-2e52ac80-b49c-11eb-95d3-0fe605da64d2.png)


(a. Sender and Reciever node establishes a connection with Server node, <br>
 b. Sender node uploads a file, informing the Server node, <br>
 c. Reciever node queries the Server node for file, <br>
 d. Server node returns reference and location of file to Reciever node, <br>
 e. Reciever node requests file at given location, <br>
 f. Sender node returns, request transfers file to Reciever node)

### Node types

#### Server

The server node is responsible for being the communication node between the sender and receiver node, it can be also referred to as the bootstrap/master node. It starts up without establishing any outbound connections and waits for the other nodes to connect. This node is set to be a DHT server node, meaning that whenever an inbound established connection updates its DHT references (uploads a file, or joins the network for the first time), the server node updates its own DHT allowing other nodes in the network to access the file. It is the node which must finish execution, thereby shutting off its daemon, last.

#### Sender

The sender node attempts to upload several files to showcase the functionality, it is meant to be the &quot;provider&quot; node, publishing a file, and advertising its availability. The node starts up by establishing an outbound connection to the server (bootstrap) node. It attempts to upload a file of format &quot;.txt&quot; which fails because of the format filter. It then attempts to upload a file of format &quot;.igc&quot; and succeeds. When the file is uploaded successfully a reference to it is made in the sender node&#39;s DHT and the server (bootstrap) node is informed about it. The sender node keeps the connection alive with the server node, as it is the only one containing a copy of the file. The sender node must assure it does not finish execution (shutting off its daemon) before the receiver file retrieves the uploaded content.

#### Reciever

The receiver node demonstrates the ability of the network to indirectly discover each other and send files through direct communication. This node starts up by establishing an outbound connection with the server (bootstrap) node, before attempting to retrieve a file from the network after a short period of waiting (to assure deterministic order). After retrieving the file, the node stops execution, shutting off its daemon.

It is preferable that the node does not try to query the file before it is uploaded by the sender node. In theory though, the receiver node&#39;s query would be pending until the sender node&#39;s file reference propagates throughout the network, after which the file would be requested and received, posing no problems.

### Docker

To be able to run our code as separate nodes in a controlled and isolated way we have utilized docker. Dockeraztion of the code repo allows us to save the code as images. These images reflect a particular state of the repo, meaning we can create multiple images each serving a different purpose in the demonstration. The dockerfile configuration in use is standard:

![DockerFile](https://user-images.githubusercontent.com/60131869/118241231-34e12400-b49c-11eb-9e58-5cc3c98fae91.png)

The docker first defines a lightweight linux instance called Alpine to use as the code environment. After which it installs the needed packages onto the Alpine instance. It then defines the working directory and populates the module cache. It downloads all the necessary dependencies and build&#39;s the main.go file, before running main.

The docker-compose-file for demo is initiated like this: <br>
![DockerCompose](https://user-images.githubusercontent.com/60131869/118241224-327eca00-b49c-11eb-88b1-7f5f7ee2dfba.png)

Docker compose allows us to run these images as containers simultaneously. In the docker-compose.yml file we can define helpful things that determine how this environment is run. In our docker compose file we define 3 nodes serving our demonstration purposes. For each of the service we also define build configuration, something which is not used in the demonstration as images are gathered from docker hub, but something might be of use later. We also define the port set up of each of the services, exposing and binding a port for each of them, allowing for communication outside of the network. This also is commented out as our demonstration contains only local communication between the 3 containers.

### How to run

This project requires golang and docker to be installed on your machine. To run the demo from your local IDE, create a new project of a cloned/forked version of the project. Open a terminal at the location of your local project repository. Make sure you have the latest images available by calling &quot;docker compose pull&quot;. When the latest version of the images has been pulled you can run the demo by calling &quot;docker compose up&quot;. After all the containers have finished their execution, don&#39;t forget to clean up your docker environment by calling &quot;docker compose down&quot;. A guide on how to run the demo on a ubuntu instance can be found in the project repo wiki.

## Further Development

With plans to continue development on the open source, there are still features to be implemented before it can be considered a publicly available service, something which the team wishes to eventually achieve.

### PGFS search

To allow for a more useable application, the team needs to develop an efficient, and keeping with the theme, decentralized way to query for specific data. After the initial project period, the team plans to investigate implementing the search functionality following a scientific paper describing this problem. This is further described within the Search Report within the project wiki. The search API could be implemented as a more generic open-source repository, allowing other projects to use it as well.

### GUI

For this service to become useable by the general userbase, a GUI would have to be implemented to fit the backend functionalities. The team has not yet decided what language the frontend will be written in, but what is certain is that it will be a mobile application. What the team has in mind is to create a graphical interface which a user can use to upload their .igc files and search after other people’s files in the network. In later development a more streamlined way to retrieve the .igc files, after the flight is over, should be discussed. A way to graph the available .igc files in an intuitive way should also be considered for future expansion.

## Conclusion
The project has been a great success. For this group, the learning outcome from this project-approach has improved our general developer-skills, as well as improving our knowledge of various new concepts within cloud technologies by a large margin. Of nature, this project has had more of a research-centric approach than your standard project. The research condoned in relation to the project has helped us in developing the program, with all its advanced features. Staying with the theme of complete decentralization came with its own set of challenges. As time was short, and much had to be done, we did not implement everything we wished for this program. Developing all desired functionality is a gargantuan task, and takes way more time than the project time-scope to accomplish. At this point, we are sure that we have a firm grasp on where the program is heading next, and we are aiming to further develop these features in the near future.