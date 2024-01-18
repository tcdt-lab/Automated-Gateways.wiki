To facilitate communication between various networks, we created a relay that enables different Hyperledger Fabric instances to connect and utilize specific services from the chaincodes they have permission to access. In this section, we'll delve into the source code components that make up the relay functionality.

<img width="707" alt="Relay_v2" src="https://github.com/tcdt-lab/Automated-Gateways/assets/83594673/2ad84610-8362-4d9c-abd2-a027ccb12ec2">

# Message Handler

This section is developed based on the [gRPC technology](https://grpc.io/). To make connection happen between different blockchain. a gRPC [server](https://github.com/tcdt-lab/Automated-Gateways/tree/main/relay/internal/offchain/server) and a gRPC [client](https://github.com/tcdt-lab/Automated-Gateways/tree/main/relay/internal/offchain/client) are developed. 

Our server handles incoming messages from other blockchains. Upon receiving a message, it forwards it to the mediator only if it originates from a blockchain with proper permissions. The server examines the source of each message by extracting information from its certificate and verifying it with the permissioned blockchain smart contract(explained in the authentication part). Once the system processes the received message, the server sends an appropriate response back to the client.
The methods that we have for the server are:
* GetPermittedNetworkInfo: It retrieves the details of a permissioned network based on its address. In practical situations, a client needs to provide its own address to the server to obtain its information, particularly its unique identifier(id) on the host blockchain. The received identifier is essential for subsequent interactions with the host blockchain.
* GetPermittedMethodsList: Taking an ID as input, this method will provide a list of methods that are accessible to a client.



