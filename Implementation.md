In this page we are willing to give more detailed information to the users of the project. Thing will be dicussed are :  

* **Infrastructure** that we deploy our code on
* **Smart Contracts** Structure
* **Relays** Structure


## Infrastructure

The foundation of our setup comprises three Virtual Private Servers (VPSs), all of which run the Ubuntu Server operating system. On each of these VPSs, we operate a separate instance of Hyperledger Fabric. Within each Hyperledger Fabric network, there are three distinct organizations: two peer organizations and one orderer organization. Every peer organization is equipped with two peer nodes and one Certificate Authority (CA). The orderer organization is composed of three orderer nodes and utilizes the RAFT consensus mechanism.

An aspect that sets our infrastructure apart is our approach to managing networks and containers. We've chosen to deploy each organization on a separate Docker daemon. Although this adds a layer of complexity, it enables us to achieve a more accurate simulation of real-world scenarios given the limitations of our available VPSs and overall infrastructure resources. If you're interested in replicating our setup, we strongly recommend reviewing the Docker Compose files located in the [config](https://github.com/tcdt-lab/Automated-Gateways/tree/main/config) folder.

![Blank diagram (1)](https://github.com/tcdt-lab/Automated-Gateways/assets/83594673/43d7cafe-f14d-4007-ae6a-1de1b783c558)



In order to gain more insight about the configuration of he channel you can take a look at our [configtx.yaml](https://github.com/tcdt-lab/Automated-Gateways/blob/main/config/configtx.yaml).


## Smart Contracts Structure

As it was mentioned in architecture part,we have developed two smart contracts. In this section we go through each of these contracts. Smart contracts can be found [here](https://github.com/tcdt-lab/Automated-Gateways/tree/main/smartcontracts). 

### Data Exposure Chaincode

This chaincode is in charge of handeling which method can be exposed and to who it can be exposed. There are two main structures in this smart contract:

1. ExposedMethodAsset -> the asset that keeps information about exposed methods. Exposed methods are ones that  known and registered hyperledger network can invoke through interoperatibility process. This asset contains information like ChannelName,ChaincodeName,MethodName,MethodID. Method ID is the ID thaty we use to retrive the exposed methods information from the ledger.
2. MethodsOwnerAsset -> it is an asset which connects a network to methods available to it.

There are methods that can make the goals of his chaincode happen:

* ExposeMethod: Here we give the information of he chaincide we want to exposed
* AssetExists: check if an specific asset is available on server
* GetMethodAsset:get informationo of a method asset
* GetMethodsOwnerAsset:get information of method owner asset. by method owner we mean the network that has access to the mehod and can invoke it.
* AssignMethodToOutsider: opening access for invokation of a method to an outsider netwrok
* removeAccessToMethod: remove access of the an outsider network 
* removeOutsiderWholeAccess: eliminate the whole access of a network to the methods. after calling this method, the network cannot invoke any exposed method.

### Managment Chaincode
This chaincode is in charge of registering and handeling outsider networks. the information we gathered about an outsider network consist of Username, Password, Name, IP and ID. The methods this smart contarct supports are these:

* CreateOutsiderAsset: Creation of managment chaincode
* OutsiderExists: check if outsider is already existed
* GetOutsiderAsset: retrive the information of an outsider network
* UpdateOutsiderAsset:updating the outsider information
* DeleteOutsiderAsset: removing outsider asset
* GetLastOutsiderID: get last registered ID. This method helps to generate new IDs.


## Relay Structure

The relay is divided into two main sections: one tailored to the specific network and another that functions independently of any particular network. These two components each serve distinct purposes.

* The Network Neutral part acts as a bridge between two blockchains, irrespective of their specific types. This component operates independently from the offchain segment and is responsible for initiating and managing the exchange of messages between the two networks, regardless of their individual characteristics. This part employs technologies like sockets and Public Key Infrastructure (PKI) for authentication. It's important to note that this section will be developed using the Go programming language.

* The Network Specific part is where our relay becomes integrated with our specific network. This component is typically built using the Software Development Kits (SDKs) provided by the creators of the respective network. In our project, we'll utilize the Hyperledger SDK to establish a connection between the Network Neutral part and the blockchain.
 
