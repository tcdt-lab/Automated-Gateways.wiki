To facilitate communication between various networks, we created a relay that enables different Hyperledger Fabric instances to connect and utilize specific services from the chaincodes they have permission to access. In this section, we'll delve into the source code components that make up the relay functionality.

<img width="707" alt="Relay_v2" src="https://github.com/tcdt-lab/Automated-Gateways/assets/83594673/2ad84610-8362-4d9c-abd2-a027ccb12ec2">

# Message Handler

This section is developed based on the [gRPC technology](https://grpc.io/). To make connection happen between different blockchain. a gRPC [server](https://github.com/tcdt-lab/Automated-Gateways/tree/main/relay/internal/offchain/server) and a gRPC [client](https://github.com/tcdt-lab/Automated-Gateways/tree/main/relay/internal/offchain/client) are developed. 

Our server handles incoming messages from other blockchains. Upon receiving a message, it forwards it to the mediator only if it originates from a blockchain with proper permissions. The server examines the source of each message by extracting information from its certificate and verifying it with the permissioned blockchain smart contract(explained in the authentication part). Once the system processes the received message, the server sends an appropriate response back to the client.
The methods that we have for the server are:
* GetPermittedNetworkInfo: It retrieves the details of a permissioned network based on its address. In practical situations, a client needs to provide its own address to the server to obtain its information, particularly its unique identifier(id) on the host blockchain. The received identifier is essential for subsequent interactions with the host blockchain.
* GetPermittedMethodsList: Taking an ID as input, this method will provide a list of methods that are accessible to a client.
* InvokePermittedMethod: it receives service calling from the outsider blockchains and return and returns the response tot them.
* StartServer: it starts the server based on the configuration determined in the  file (a sample of a config file can be seen [here](https://github.com/tcdt-lab/Automated-Gateways/blob/main/relay/cmd/config.yaml)).

the client part handles sending messages from the host blockchain to outsiders and getting response. It contains these methods:
* GetNetworkInformation: getting the information of the host blockchain stored on the outsider blockchain.
* GetAccessibleMethodsList: getting the list of the methods host blockchain has access to.
* InvokeAccessibleMethod: invoking an available service on the outsider blockchain

# Mediator
[The Mediator component](https://github.com/tcdt-lab/Automated-Gateways/tree/main/relay/mediator) plays a crucial role in linking various relay components together. It facilitates connection to the blockchain network, enables the sending and receiving of data and services to external blockchains, and allows the management of permitted/accessible networks and methods.
## Interfaces

Three main [interfaces](https://github.com/tcdt-lab/Automated-Gateways/tree/main/relay/mediator/interfaces) are written for the implementation of each new blockchain network that this library can manage. These interfaces form the foundation for implementing the factory design pattern.
These interfaces are:
* IAccessibleNetworkMediator
* IPermittedNetworkMediator
* IPermittedMethodMediator

## Factory Design Pattern
Factory design pattern is one of the most useful design patterns in software engineering with purpose of promoting loose coupling and flexibility in the code. for more information about this pastern you can see [this link](https://medium.com/@swabhavtechlabs/implementing-the-factory-design-pattern-in-golang-a-comprehensive-guide-36d351b53e3a). 
In this library we utilised this pattern for making code extendable in case of supporting new blockchains in addition to one is supported currently.

For each blockchain that the library supports, there should be an implementation of interfaces mentioned in previous section as it has been done in regard with hyperledger fabric ([here](https://github.com/tcdt-lab/Automated-Gateways/tree/main/relay/mediator/hlf_mediator)).
Then for creation of a mediator entity, the [MediatorFactory](https://github.com/tcdt-lab/Automated-Gateways/blob/main/relay/mediator/MediatorFactory.go) will return the proper implementation of the interface. All the mediators should be created through MediatorFactory for a proper usage in the code.

## Files 
The go files in mediators are consist of:
* MediatorFactory: This file is in charge of handling factory design pattern and generating the proper instance of mediator(based on the blockchain type).
* IopMediator: This class is mainly used by CLI and Message Handler components. It is in charge of policy management and calling services both on the host blockchain and destination blockchain.
* interfaces/IAccessibleNetworkMediator: an interface for managing accessible networks.
* interfaces/IPermittedNetworkMediator: an interface for managing permitted networks.
* interfaces/IPermittedMethodMediator: an interface for managing permitted methods.
* hlf_mediator/HlfAccessibleNetworkMediator: an implementation of IAccessibleNetworkMediator for Hyperledger fabric. It connects the mediator to Hyperledger fabric specific chain connector.
* hlf_mediator/HlfPermittedNetworkMediator: an implementation of IPermittedNetworkMediator for Hyperledger fabric. It connects the mediator to Hyperledger fabric specific chain connector.
* hlf_mediator/HlfPermittedMethodsMediator: an implementation of IPermittedMethodMediator for Hyperledger fabric. It connects the mediator to Hyperledger fabric specific chain connector.

# Chain Connector
[This section](https://github.com/tcdt-lab/Automated-Gateways/tree/main/relay/internal/onchain) is in charge of connecting relay to the blockchain. In this section, there is a dedicated file for each policy smart contract that serves as a direct connection to the respective smart contract. Thus we have these files:
* accessible_network_handler/HlfAccessibleNetwrokImpl: this file connect the library to the smart contract that manages Accessible Networks.
* permitted_network_handler/HlfPermittedNetworkImpl:  this file connect the library to the smart contract that manages Permitted Networks.
* permitted_method_handler/HlfPermittedMethodImpl:  this file connect the library to the smart contract that manages Permitted Methods.

For each network our library supports there should be a chain connector file responsible for connecting library to smart contract policies. The implementation of each file should be based on the tutorials provided by the network creators (For hyperledger fabric please look at [this](https://github.com/hyperledger/fabric-samples/tree/main)). 

# CLI
![Screenshot from 2024-01-22 17-16-38](https://github.com/tcdt-lab/Automated-Gateways/assets/83594673/826053d4-9d23-4828-9916-2b26386b3c50)
[The Command Line Interface](https://github.com/tcdt-lab/Automated-Gateways/tree/main/relay/iop_cli) component is in charge of creating a channel between server admin and interoperability modules, which A schematic view of its navigation map is shown above. Through this channel server admin can handle the policies and  calling services on  other blockchains. 
The design and implementation of this is based on a [Finite-state machine](https://en.wikipedia.org/wiki/Finite-state_machine).
This component consist of these files:

* CliFsmHandler: This file contains implementation of Finit-State Machine. 
* CliAccessibleNetworkHandler: This file contains action functions of the states related to managing Accessible Networks.
* CliPermittedMethodHandler: This file contains action functions of the states related to managing Permitted Networks
* CliPermittedNetworkHandler: This file contains action functions of the states related to managing Permitted Networks.
* CliIopHandler: This file contains action functions of the states related to managing Interoperability interactions like calling services on other blockchain, etc.

All action functions show proper options to the user and based on the user selection they call respective method on mediator component.
A schematic of FSM on which this component is design is illustrated below:

![CLI-FSM (1)](https://github.com/tcdt-lab/Automated-Gateways/assets/83594673/7cca1097-74e7-4281-bfe8-cc8bf412d96a)

