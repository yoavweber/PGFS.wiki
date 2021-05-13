# Implementing Search 

As a standard user, one of the hardest aspects of using IPFS is the ability to search for files. In our project, we tried to implement a search feature. Although we didn't manage to implement one, we condoned extensive research to understand how to implement a search function to IPFS. IPFS is built in a way where searching for files is supposed to be difficult. In the following document we are presenting:
* Current Implementation of search in IPFS
* The approaches we took to implementing search to our program, and why they failed 
* Future steps - how would we implement the search  


# Search on IPFS
As IPFS is a fairly new technology, we only managed to find one single attempt of implementing search for IPFS: [IPFS-search](https://github.com/ipfs-search/ipfs-search). 

IPFS-search is a centralized search engine that crawls the IPFS-network by taking advantage of logs to monitor the file add events for other peers. It works in the following way:
1. ipfs-search monitors the DHT-record of the node it is installed on, and updates on any add-file event
2. The crawler is adding the file-CID to a hash queue, which is then processed to distinguish between files and directories
3. The files are sent to the Apache-Tika service, which extracts the metadata from the file
4. The extracted information of the crawled files will be stored on [Elasticsearch](https://www.elastic.co/elasticsearch/), to then be indexed and be available to search for the public.

This works good and well, but it does not fall in line with our vision for this program. This type of searching, would fall in the pool of centralization. We aimed to keep the program completely decentralized, as this was one of the main aspects we set out to accomplish during the development of our program. Implementing a similar search-engine would create conflict with our vision of how our program should work. We decided not to use IPFS-search as a solution, since the solution is centralized. We wanted to explore and develop more decentralized solutions.


# Search Implemntation Road Map
### 1. DHT
The first step we took was trying to understand how a node can find any information. We learned that the nodes can find the information they need by utilizing a DHT (Distributed Hash Table).
#### Understanding DHT
IPFS uses DHT as a fundamental component of the content routing system. It maps what the user is looking for, to the peer that is storing the content. There are 3 types of key-value pairings:
1. Provider Records: These records map a data-identifier (i.e., a multihash of data-content) to a peer that has advertised that they have, and are willing, to provide you with the set content.
2. IPNS Records: These records map an IPNS key (i.e., hash of a public key) to an IPNS record (i.e., a signed and versioned pointer to some path like `/ipfs/bafyXYZ`)
3. Peer Records: These records map a peerID (i.e., a hash of a private key) to a set of multiaddresses, at which the peer may be reached at.


#### Altering the DHT-functionality
Being aware of the fact that the DHT is storing all the content, we tried to manipulate the DHT-implementation to store a search-index as a key. Then we would simply allow the node to query the DHT by content-name.

At first, we attempted to put data to the DHT using the CLI-commands of IPFS, but the CLI (Command Line Interface) didn't support putting arbitrary values in the DHT. Therefore, we tried to modify the DHT implementation from the codebase.


#### Why it did not work

The major problem with this approach was that the [DHT implementation](https://github.com/libp2p/go-libp2p-kad-dht) is located outside of the IPFS main repository as part of the libp2p-libraries. In the short time that we had to complete the project, we decided it would not make sense to modify the implementation of yet another library.

Another reason that held us back was the effects that such change could take on the IPFS network. As mentioned, the DHT is a fundamental part of how the IPFS network actually works. Modifying it can lead to grave results, even going as far as rendering the network useless. Even in a project of this size (both time- and development-wise), it did not make sense to ambitiously take on this gargantuan task.

### 2. Retrieve all the files from the network itself
We decided to explore the possibility of simply querying all of the files currently available in the network, and give the client the responsibility of filtering the files and retrieving the right content. Although this approach would not be scalable, whatsoever, on a large IPFS network, it might have worked for a project of smaller scale.

#### Why it did not work
Unfortunately, currently, the IPFS API does not allow this kind of request. We could, in theory, have parsed the IPFS logs and find every single add event for the entire network. Due to time-limitations, and further discussing the drawbacks of this solution, it was deemed to be unfitting for this project. The bottom line, and biggest issue, for this implementation of search is the amount of data the program would have to go through to find a specific file. If the network would get big enough, with enough nodes, this would have catastrophic consequences. Theoretically, if the program had 1000 concurrent users, and a search-request had been issued, the program would, in a worst-case scenario, have to go through all 999 other nodes and their content to find the requested content.

### 3. IPNS and DNSLink
The last step we took was to try to use the name-system associated with IPFS, known as IPNS, to implement the search-functionality.
#### What is IPNS
IPNS stands for InterPlanetary Name System. IP<b>F</b>S files are immutable, meaning that every time a node would update a file, it would generate a new CID (Content-ID). IPNS solves this issue, as it is functionally a pointer to the current version of a file from the same "owner".

#### What is DNSLink
DNSLink allows a user to store a link, by storing any DNS domain-name in a TXT-based record. 

#### Possible solution
Creating a text file that would contain the keyword as a key and a list of all related CIDs as values, then relate this to an IPNS link, which is stored in the DHT.

### Why it did not work
There is not much information about DNSLink and its integration with IPFS. We could not find any information on how to create a TXT record in IPFS. Even the [official DNSLink documentation](https://dnslink.io/update) had no information about this. We also attempted to contact developers in the IPFS IRC channel, but unfortunately we didn't manage to get any response.

Another problem with IPNS is that only the node that created the IPNS entry could update it. We found out about it in a [github thread](https://github.com/ipfs/go-ipfs/issues/5967). This means that only one node in the network would be responsible for the routing file, and therefore this would create a single point of potential failure. If this node went offline, the whole system would be rendered useless, again!


#  Future steps - how would we implement the search  
Although we didn't manage to implement the search in our project, we have a general idea on how to do so in the future. This idea is mainly based on a scientific paper we stumbled upon when looking for any information we could find on the topic.
### Siva - IPFS Search Engine
During our research, We came across a scientific paper called "Siva" which proposes a possible solution on how to implement search on IPFS.
The proposed solution was to create an inverted index of keywords called search-index, for the published content. Every peer in the network would participate in building and maintaining the inverted index for the files shared over IPFS. The search index would be stored in a separate DHT. Each peer would store a portion of the search index to improve the search efficiency. Adding a file would work in the following way:
1. The metadata of the file would be extracted from the file
2. After metadata extraction, if the added file is a text file, the text content is analyzed for keywords.
3. When the metadata and the weighted keyword list are generated, the CID of the processed file with its list of representative keywords and metadata is sent to the corresponding peers to be inserted/updated in their search-index DHT portion.

#### Caching
The Siva-paper also proposed implementing caching to the engine, to improve the search performance.
When a peer would make a search-query, the hash of the query, as well as a part of the result, is stored in a form of a database-file (an example for potential db-system can be OrbitDB) by the issuer node. It would then be served to other peers who queried for the same key-words.



# Refrences
## DHT
[IPFS 0.5 Content Routing Improvements: Deep Dive \| IPFS Blog & News](https://blog.ipfs.io/2020-07-20-dht-deep-dive/)

[Understanding how the DHT is implemented · Issue #1396 · ipfs/go-ipfs · GitHub](https://github.com/ipfs/go-ipfs/issues/1396)

[A Brief Overview of Kademlia, and its use in various decentralized platforms \| by Kevin Leffew | Coinmonks | Medium](https://medium.com/coinmonks/a-brief-overview-of-kademlia-and-its-use-in-various-decentralized-platforms-da08a7f72b8f)

## IPNS
[How to add a site to IPFS and IPNS. IPFS allows to place p2p content inside… \| by Jonybang | Coinmonks | Medium](https://medium.com/coinmonks/how-to-add-site-to-ipfs-and-ipns-f121b4cfc8ee)

[Private IPFS Networks \| MRH.io - Mark Robert Henderson](https://mrh.io/ipfs-private-networks/)

[GitHub - ipfs/go-ipns: Utilities for creating, parsing, and validating IPNS records](https://github.com/ipfs/go-ipns)

## Search
[ipfs-search](https://ipfs-search.com/#/search)

[Siva Research Paper](http://www.bncss.org/index.php/bncss/article/viewFile/114/118)