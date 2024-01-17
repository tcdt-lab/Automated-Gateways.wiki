In this part, we go into the Policy section in depth. The Policy Section includes three smart contracts that enforce rules set by the admin for the system. These smart contracts manage the access level from a source blockchain to the methods of smart contracts of a outsider blockchain. 

These smart contracts are:
* [accessible-netwrok-managment-contract](https://github.com/tcdt-lab/Automated-Gateways/tree/main/smartcontracts/accessible-netwrok-managment-contract)
* [permitted-network-management-contarct](https://github.com/tcdt-lab/Automated-Gateways/tree/main/smartcontracts/permitted-network-management-contarct)
* [permitted_methods_contract](https://github.com/tcdt-lab/Automated-Gateways/tree/main/smartcontracts/permitted_methods_contract)

## accessible-netwrok-managment-contract
This chaincode manages the information of the outsider blockchains that host blockchain have access to. This smart contract includes these methods:
* CreateAccessibleNetwork: creates an accessible network entity 
* AccessibleNetworkExists: checks if an accessible network entity exists
* RemoveAccessibleNetwork: removes an accessible network entity
* UpdateAccessibleNetwork: updates an accessible network entity
* GetAccessibleNetwork : returns an accessible network entity based on the input id
* GetAllAccessibleNetworksByAddress: returns accessible network entity based on the address.

## permitted-network-management-contarct
This chaincode manages the information of the outsider blockchains that have access to the host blockchain. This smart contract includes these methods:
This smart contract. This smart contract includes these methods:
* CreatePermittedNetwork: creates a permitted network entity
* GetPermittedNetwork: returns a permitted network by id
* GetPermittedNetworksByIndex: in case of registering multiple permitted network with the same address (with different IPs for example), this method returns permitted network entities based on address and index of the id.
* PermittedNetworkExists: checks if a permitted network exists.
* RemovePermittedNetwork: removes a permitted network entity
* UpdatePermittedNetwork: updates a permitted network entity
* GetPermittedNetworks: it gets an address and returns all the permitted networks registered with that address

## permitted_methods_contract
This chaincode controls the services and methods within a particular chaincode of the host blockchain, allowing access to a specific outsider blockchain. This chaincode contains these methods:
* AddPermittedMethod: creates an entity of the permitted method
* GetPermittedMethod: get a permitted method with id
* GetPermittedMethodsByIndex: getting permitted methods of an specific permitted network with index
* PermittedMethodExists: check if a permitted method exists
* RemovePermittedMethod: removes a permitted method
* UpdatePermittedMethod: updates a permitted method
* GetPermittedMethodsByNetworkId: get all permitted methods of a specific permitted method




