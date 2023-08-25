# **Welcome to the Automated-Gateways wiki!**

In this document, which we will update as we make progress in the project, our aim is to help readers grasp the projects, its APIs, and how it's done. To achieve this, we start by talking about the design, then we show some real-life examples. Later on, we explain the framework we've set up and touch on practical details like smart contracts and relay.

The objective of this project is to improve the interoperability of different blockchain networks by developing smart contract gateways that can interact with multiple networks. These gateways will automate, trace, and secure the process of submitting transactions to other blockchain networks.

To achieve this goal, the project will involve creating smart contract gateways for various blockchain networks, including those using the same platform, as well as gateways to submit transactions to heterogeneous networks. The initial focus will be on developing gateway smart contracts for connecting multiple separate Hyperledger Fabric networks, and the next step will be to create gateways to connect Hyperledger Fabric to other heterogeneous networks, such as Hyperledger Indy and Besu.

The project's primary objective is to evaluate system-level and large-scale integrations, which will be accomplished by setting up an extensive network of blockchains using Hyperledger Fabric as the source blockchain and other networks as destination networks.

Overall, the project aims to enhance the efficiency, security, and traceability of cross-blockchain transaction submissions, thereby improving the overall functionality of blockchain technology.

# Architecture
The architecture we followed is heavily based on the paper [Enabling Enterprise Blockchain Interoperability with Trusted Data Transfer (Industry Track)](https://doi.org/10.1145/3366626.3368129). In this paper authors introduced a system design for blockchain interopertibility. It consists of two major parts : 
* Relay : Which includes a part utilizing Protocol Buffer for communication and the other part which utilizing SDK provided by blockchain network in order to connect relay to the network.
* System chain codes : which handle policies of the system.

In the picture below you can see overall architecture proposed by the authors:
![arch1](https://github.com/tcdt-lab/Automated-Gateways/assets/83594673/88088655-2db0-4bc1-8c9b-a3e3f4d129e6)

Considering the designed proposed above, we come up with an architecture through which we try to connect two different Hyperledger Fabric networks at the first step and then add Hyperledger Besu to the system. To reach this purpose, we will connect two networks by a component named Relay. Relay  is a component which is aimed to send and receive messages between different networks. It contains two parts.

1. **Network Neutral Part (NN)**: The purpose of this component is to establish a connection between two separate Relays, regardless of the networks they represent. Through this section, the Relays will be interconnected. The development of this Relay section will be based on the gRPC protocol.

2. **Network Specific Part (NS)**: The information received from the Network Neutral Part will be forwarded by the network-specific section to the respective network using the client SDK. Subsequently, this section will receive the information and transmit it externally utilizing the Network Neutral part of a Relay.

For connecting two different networks, a Relay is dependent on supporting smart contracts. These supporting smart contracts are :
1. **Data Exposure Contract (DEC)**: determines which data and function method can be exposed to the other networks based on the defined policy (which is defined based on key values structure in the Blockchain dB).
2. **Management Contract(MC):**  maintains identification and configuration of the other networks , and other contracts use it for communicating with other networks. 


These supporting smart contracts and The relay module comprising Interoperability Module (IOP). The picture below illustrate a simplified architecture diagram which shows the components and their relations.




When other Blockchain networks want to use our approach they need to do these steps:
* Implement supporting smart contracts based on their blockchain network system considering the model implemented in our architecture

* Implementing Network Specific section based on the client SDK of the target blockchain network.


# Real-Life Scenarios
#Implementation
## Chaincodes
## Relay
### MetaData
