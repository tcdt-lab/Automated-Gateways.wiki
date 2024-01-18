Here we talk about [the main data types](https://github.com/tcdt-lab/Automated-Gateways/blob/main/relay/data_types/DataTypes.go) that we use to handle the policy management and make communication happen. 

## MethodInfo
MethodInfo is the entity we use to  handle the methods and services which are available to the host blockchain or available to the outsider blockchain. This entity has fields such as:
* PermittedMethodId: the id of the method on the blockchain
* Name: the name of the method
* Chaincode: the name of the chaincode in which the method is written
* Channel: the name of the channel in which the chaincode is stored
* InputArgs: types of input args to be sent to the method
* OutputArgs: type of expected outcome

## PermittedNetworkInfo
PermittedNetworkInfo is the entity we use to  handle the the netwroks that have access to host blockchain. This entity consist of these fields:
* NetworkName: the name of the network
* IP: the IP address of network
* ADDRESS: address of the network. This address should b as same as the CommonName on the certificate issued for the permitted. This cert will be used for cert-based authentication.
* CompanyName: name of the company owns the network
* PermittedNetworkId: the Id of permitted network on the host blockchain

## AccessibleNetworkInfo
* * NetworkName: the name of the network
* IP: the IP address of network
* ADDRESS: address of the network. 
* CompanyName: name of the company owns the network
* AccessibleNetworkId:the Id of accessible network on the host blockchain

