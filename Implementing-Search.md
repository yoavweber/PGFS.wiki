# Implementing Search 

One of the pain points in using IPFS for a standard user is the ability to search for files. In our project, we tried to implement a search feature. Although we didn't manage to implement one, We did extensive research to understand how to implement search on IPFS. In the following document We would present:
* Current Implementation of search in IPFS
* The approaches we took and why they failed 
* Future steps - how would we implement the search  


# Search on IPFS
We managed to find only one search implementation for IPFS: [IPFS-serach](https://github.com/ipfs-search/ipfs-search). 

IPFS-search is a centralized search engine that crawls the network by taking advantage of IPFS logs to monitor the file add events for other peers. It works in the following way:
1. ipfs-search monitor the DHT record update add file event
2. The crawler is adding the file CID to a hash queue, which is processed to distinguish between files and directories
3. The files are sent to Apache-Tika service, which extracts the metadata from the file
4. The extracted information of the crawled files will be stored on Elasticsearch(https://www.elastic.co/elasticsearch/) to be indexed and be available to search for the public


We decided not to use IPFS-search as a solution since the solution is centralized, and we wanted to explore more decentralized solutions.


# Search Implemntation Road Map
### 1. Manipulating DHT
The first step we took was to try to understand how a node can find information, we learned that the nodes can find the information they need using a DHT.
#### Understanding DHT
IPFS uses DHT as a fundamental component of the content routing system. It maps what the user is looking for to the peer that is storing the content. There are 3 types of key-value pairing:
1. Provider Records: These map a data identifier (i.e., a multihash) to a peer that has advertised that they have, and are willing, to provide you with that content.
2. IPNS Records: map an IPNS key (i.e., hash of a public key) to an IPNS record (i.e., a signed and versioned pointer to some path like `/ipfs/bafyXYZ`
3. Peer Records: map a peerID to a set of multiaddresses at which the peer may be reached
 


####  Possible Solution
Knowing that the DHT is storing the content, we tried to manipulate the DHT implementation to store a search index as a key. Then simply allow the node to query the DHT by name. 

At first, we tried to put data to the DHT using the CLI commands, but the CLI didn't support putting arbitrary values in the DHT. Therefore, we tried to modify the DHT implementation from the codebase.


#### Why it did not work
The major problem with this approach was that the [DHT implementation](https://github.com/libp2p/go-libp2p-kad-dht) is outside of the IPFS main repository, as part of the  libp2p project. For the short time that we had to complete the project, we decided it would not make sense to modify the implementation of another library. 

Another reason that held us back was the effects that such change could take on the IPFS network. As mentioned, the DHT is a fundamental part of the IPFS network, and modifying it can lead to unwanted results, even in a small project as such.

### 2. Retrieve all the files from the network
 We decided to explore the possibility of simply querying all of the files, and give the client the responsibility of filtering the files and retrieving the right content Although this approach would not be scalable on a large IPFS network, it might work for a small-scale project.

 #### Why it did not work
Unfortunately, currently, the IPFS API does not allow this kind of request. We could have to parse the IPFS logs and find the add events, but we do so due to time limitations. 

### 3. IPNS and DNSLink
The last step we took was to try to use IPFS name system to implement the search.
#### What is IPNS
IPNS stands for interplanetary name system. IPFS files are immutable, meaning that every time a node would update a file, it would generate a new CID. IPNS solves this issue, it is a pointer to the current version of a file.

#### What is DNSLink
DNSLink allows a user to store a link using any DNS domain name in a TXT record name. 

#### Possible solution
Creating a text file that would contain the keyword as a key and a list of all related CID as values and relate it to an IPNS link which is stored in the DHT.

### Why it did not work
There is not much information about DNSLink and its integration with IPFS. We could not find any information on how to create a TXT record in IPFS, and even the [official DNSLink documentation](https://dnslink.io/update
) didn't have this information. We also tried to ask in the IPFS IRC channel, but unfortunately didn't get any response.

Another problem was with IPNS, only the node that created the IPNS entry could update it. We found out about it in a [github thread](https://github.com/ipfs/go-ipfs/issues/5967). This means that only one node in the network would be responsible for the routing file, and therefore would create a single point of failure.


#  Future steps - how would we implement the search  
Although we didn't manage to implement the search in our project, we have an idea on how to do so in the future, which is mainly based on a scientific paper.
### Siva - IPFS Search Engine
During our research, We came across a scientific paper called "Siva" which proposes a possible solution on how to implement search on IPFS.
The proposed solution was to create an inverted index of keywords called search-index, for the published content. Every peer in the network would participate in building and maintaining the inverted index for the files shared over IPFS. The search index would be stored in a separate DHT. Each peer would store a portion of the search index to improve the search efficiency. Adding a file would work in the following way:
1. The metadata of the file would be extracted from the file
2. After metadata extraction, if the added file is a text file, the text content is analyzed using
3. When the metadata and the weighted keyword list are generated, the CID of the processed file with its list of representative keywords and metadata is sent to the corresponding peers to be inserted/updated in their search-index DHT portion.

#### Caching
Siva also proposing to implement caching, to improve the search performance.
When a peer would ake a query search, the hash of the query and part of the result is stored in a form of a database file(An example for potential db can be OrbitDB) by the issuer node, then it will be served again to other peers who query for the same key-words.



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
[research paper](http://www.bncss.org/index.php/bncss/article/viewFile/114/118)

[ipfs-search](https://ipfs-search.com/#/search)