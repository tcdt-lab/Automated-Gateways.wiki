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


![Sequence_diagram_koosha_a1 2](https://github.com/tcdt-lab/Automated-Gateways/assets/83594673/ecfb8b04-b345-47ee-9c44-3f8771d77da5)

When other Blockchain networks want to use our approach they need to do these steps:
* Implement supporting smart contracts based on their blockchain network system considering the model implemented in our architecture

* Implementing Network Specific section based on the client SDK of the target blockchain network.

# Real-Life Scenarios

This section  aims to present user stories and potential scenarios for our system. In order to gain a deeper understanding of these scenarios, I will provide a concrete real-life example. The example discussed in this document revolves around an art shop application, which serves as a platform for a gallery named  Summer Gallery to sell its art pieces. Due to the booming business of Summer Gallery, Winter Gallery decides to sell its own assets using the website Summer Gallery is using . Each gallery utilizes a hyperledger platform to store information pertaining to their digital artworks. These digital art pieces are characterized by attributes such as size, URL, title, and more, all of which are recorded within the hyperledger-based platform along with the owner's information. Our aim is to facilitate connectivity between the hyperledger platforms of different galleries through interoperability solutions. This will enable the sale of art items and facilitate the transfer of ownership across the galleries. In the next section the example will be explained in more detail.

## Example Explanation
In our example, which will be our basis for defining the scenario we have 3 main entities:
Gallery : In our example, a gallery is an establishment that houses various artistic assets. These assets encompass details regarding the attributes of each piece and its respective owner. All the information pertaining to a gallery's assets is stored within the hyperledger fabric exclusive to that gallery. In this particular instance, we will be dealing with two galleries: Winter Gallery and Summer Gallery. Each of these galleries will possess its own dedicated hyperledger fabric, specifically tailored to preserve the information regarding the assets within that gallery.

* Art shop website : The website of the art shop offers customers the opportunity to purchase assets from the gallery. This art shop is linked to the Summer Gallery via an SDK. Additionally, the website obtains access to information from the Winter Gallery through the IOP (Interoperability Platform). The development of this platform is part of the internship project.

* End users : These individuals are regular users of the website who can make purchases of assets. When they buy an asset through the website, their name will be recorded as the owner in the asset entity information on the Hyperledger platform.

* IOP : Interoperability platform is the entity that connects hyperledger networks to each other. So far, our architecture for IOP is based on the relay modules in each network. Therefore when a network sends requests to IOP it does not do the authentication.

![unnamed](https://github.com/tcdt-lab/Automated-Gateways/assets/83594673/f5eb1716-cc37-4a8a-885b-893563248958)

## Scenarios
In this section we will discuss four different scenarios as real life examples:

* Create an Asset : Using the admin web panel of the art shop website, a gallery owner can create new assets. 
* Query All Assets : In this situation, the art shop website wants to display a complete list of all the things it has to offer to its users. So, it looks up and gathers information about all the items stored in the hyperledger fabrics.
* Purchase an Asset : this scenario explains the steps that an end user should take in order to purchase an asset.
* Remove an Asset : Again through using admin web panel, the gallery owner will remove an asset from his/her gallery 

### Create an Asset
In this scenario an asset is created by gallery owners. We assume that the Art shop gallery gives gallery owners a panel through which they can create their assets and save it on the hyperledger fabric. In this scenario the owner of Winter Gallery will create a new asset:

1. Gallery owner creates  an asset through the art shop website. 
2. Website sends the request to the Summer Gallery.
3. Summer Gallery checks the credentials and destination.
4. Summer Gallery sends the request to the IOP.
5. IOP check the destination
6. IOP sends the request to the Winter Gallery
7. Winter Gallery checks the authentication and access level
8. Winter gallery creates a new asset and returns the result to IOP
9. IOP returns the result to the Summer Gallery
10. Summer Gallery returns the result to the Website
11. The Website returns the final result to the end user


![unnamed (1)](https://github.com/tcdt-lab/Automated-Gateways/assets/83594673/de86bf7c-34f2-412d-b9bd-c37f64d1a602)


In case of error, Winter gallery returns the error as response and it will not create an asset.

### Query All Assets
This scenario involves two situations. The first situation occurs when both networks grant the website access to their information. The second situation occurs when neither network allows the website to access their information. By considering these two scenarios, we can understand the outcomes that occur when one network permits access while the other does not. The steps for this scenario are as follows:

1. User sends a request to the website to see all the assets
2. Art shop website sends a request to the Summer Gallery network.
3. Summer Gallery authenticates the sender and checks the permission of the website for access
4. Summer gallery checks the availability of its own data. 
5. Summer gallery extracts the info and send request for Winter Gallery’s info to the IOP
6. IOP sends the request to the Winter Gallery, after checking the destination
7. Winter Gallery checks the access level of the sender after authenticating the sender
8. Winter gallery checks the destination.
9. Winter galley send the information back to the IOP
10. IOP send the information back to the Summer Gallery
11. Summer Gallery adds the information received from the IOP with its own assets and return the final results to the website

### Purchase an Asset
In this scenario a user wants to purchase an asset from the Winter Gallery.  Here are the steps : 

1. The user selects the asset and pays for it.
2. Website saves the transaction info and sends a request to the Summer Gallery for a transaction on hyperledger (which change the owner of the asset on the Winter Gallery )
3. Summer Gallery checks the authentication and authorization. Then, sends request to the IOP
4. IOP checks the destination address and sends it to the Winter Gallery
5. Winter Gallery check the credentials and access level 
6. Winter Gallery checks the destination
7. Winter Gallery runs a transaction to change the owner of the purchased asset.
8. Winter Gallery returns the result to the IOP
9. IOP returns the result to the summer gallery
10. Summer Gallery returns info to the website
11. The website returns info to the end user.

### Remove an Asset 
In this scenario the admin of the Winter Gallery wants to remove an asset using the admin panel of the art shop website. The steps are:

1. Gallery owner removes an asset through the art shop website. 
2. Website sends the request to the Summer Gallery.
3. Summer Gallery checks for authentication and authorization, then checks the  destination.
4. Summer Gallery sends the request to the IOP.
5. IOP checks the destination
6. IOP sends the request to the Winter Gallery
7. Winter Gallery checks the destination and access level
8. Winter gallery removes an asset and returns the result to IOP
9. IOP returns the result to the Summer Gallery
10. Summer Gallery returns the result to the Website
11. The Website returns the final result to the end user




