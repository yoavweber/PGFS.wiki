# PGFS Project Report
## Abstract
Short summary of the conclusion!
## Introduction

## IPFS
Here goes an explanation of what IPFS truly is, in the eyes of the researcher (i.e. us!)

## Development
### Original Project Plan
The project idea consisted mainly of interrogating new technologies related to Cloud Technologies. Taking inspiration from a brief introduction in a lecture, IPFS was a topic that interested us greatly. We sought after getting to know this protocol better, on a deep and advanced level. The project seemed like a golden opportunity to explore more about this new type of technology. Learning about the IPFS-protocol and its functionality stood as a pillar for this project. The main plan consisted of three steps:
1. IPFS - Getting to know the protocol and its functionality
2. IPFS - Familiarizing us-selves, and interrogating the go-implementation of IPFS, customizing it for optimized functionality.
3. The Project Pitch - Developing an OpenSource, completely decentralized, application based on a forked, specialized version of IPFS and its libraries. The application will be used for sharing files between paragliders in a completely decentralized way. The idea of decentralization is forward-thinking, as we believe the future of the internet, and thus file-sharing, will be condoned in a decentralized manner on a much larger scale in the future. IPFS and its protocols serve as a decentralized way of sharing files. This application-idea is inspired and pitched by Mariusz Nowostawski by NTNU Gjøvik.
### What went well
The group has had an incredible amount of learning-experience from working with an entirely foreign prospect for our project. The learning-curve has been steep, yet enriching. The program serves as a "proof of concept", but what has been developed has been thorougly thought through and tested. This project does not center itself around a program, but rather the learning experience of using new technologies. *DEFINITELY NEED SOME MORE HERE* <br>
The technologies used for the program, have gone smoothly. We have:
* Successfully deployed a working instance of the program on a PGFS-node within the NTNU OpenStack-network. Communication between local PGFS-nodes and the cloud-based server-PGFS-node is working perfectly.
* Completely dockerized the "proof-of-concept"-program by utilizing docker-compose with 3 docker-containers (1 server-node + 2 client-nodes)
* Learned a lot about IPFS, as well as its go-implementation. IPFS and its libraries have been utilized during development.
### What didn't go as expected
Getting to know IPFS on a deep level was both challenging and rewarding, and it was way more time-consuming than first estimated. The application serves as a "proof of concept" at this stage. The time usage within the proposed timeframe of the project mainly consisted of the group familiarizing themselves with IPFS and its protocols. This led to the development of the program itself to slow down, as developing a program with IPFS requires a deep-level understanding of how the protocol actually works. <br> <br>
-To be replaced- The group is a diverse set of developers, as far as preferred OS goes. The three group members all develop on different platforms, one on Linux, one on Windows and one on macOS. The platform-deviation has caused some trouble with IPFS, especially in the start of the project. As IPFS is primarily built to work on Linux, the Windows-developer had issues with finding information on IPFS-related development on their platform. The Windows-user moved to Linux-based solutions, WSL and VM, to be able to understand and use IPFS properly. The macOS-developer saw no major issues in macOS, but quickly moved to an OpenStack-instance, with Ubuntu, for the convenience-factor of IPFS-documentation being Linux-based. All information, including troubleshooting, regarding IPFS is surrounded around Linux. Most work on this project has therefore been condoned in Linux. -Rewriting separately, unfinished-
### The most challenging aspects
* Here goes aspects of the project the group deemed most challenging.
* Limited Resources - Little Info for IPFS due to the "newness" of the whole concept.
* Platform-limiting factors, especially for Windows. NO info could be found regarding IPFS-development for Windows. All external development (used for help in most instances) is primarily executed in Linux.
### The learning outcome
The learning outcome for this project has been immense. Getting to know enitrely new concepts relevant to cloud technologies has been a treat. Working with IPFS and its libraries, and getting to understand them on a deeper level... +++++++
* What did we learn? IPFS being the obvious answer, but it may be worth adding stuff like interrogating a foreign repository to make it fit specialized needs.
### Total work hours
For this project, a high focus on collaboration has been prioritized. For every week of the project period, the group has had 6-12 hours of collaborative work (usually 2-3 sessions per week). The sessions have mostly happened physically (on campus) and each session usually has had a specific purpose (some sprints, some commune problem solving). In addition to these teamwork-sessions, we also split some work to work on an individual basis. This decision was made to increase the learning-outcome per individual group member for the project. The total time spent on the project for each group member, including individual work, averages at 15 hours per week.

## Implementation
### Forked go-ipfs
* changes to add function  
* attempts at a searching algorithm
### Node types
* Server
* Sender
* Reciever
### Dependencies
* Go
* IPFS
* IPFS parser?
### Docker
* Describe our dockerfile choices
* Describe our docker compose file choices
* Tutorial on how to prepare a demo (Demo is prepared by default, this is simply meant to help provide a better understanding of what the demo does)
### Demo
* How to run the demo
* Not sure how one would do it on a server, but you have to just be in the repo directory and type "docker compose up", docker will then download the relevant containers if you do not have them in your local docker repo and run the demo

## Further Development


## Conclusion



<br>Authored by<br>
<b>Yoav Weber</b><br>
<b>Milosz Antoni Wudarczyk</b><br>
<b>Kristian Amundsen Øhman-Norén</b><br>
2021, Norwegian University of Science and Technology