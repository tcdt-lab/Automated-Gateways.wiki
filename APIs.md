In this document you can see how to use the APIs provided by this library. Before reading this we highly recommend you to read [Process Flow](https://github.com/tcdt-lab/Automated-Gateways/wiki/Process-Flow).

# Using APIs

The Automated Gateways library APIs empower users to engage with the [policy management components](https://github.com/tcdt-lab/Automated-Gateways/wiki/Architecture#policy-management-component) and trigger services on alternate blockchains via authorized methods on smart contracts deployed elsewhere. To utilize these APIs, the initial requirement entails obtaining the appropriate Mediator. This is achievable by acquiring it through the factory design pattern. Once the suitable Mediator is obtained, users can interact with the policy management smart contracts, however for interacting with other blockchains and invoke services on them there would be a different approach.

# Interacting with Policy Management Smart Contracts
## Getting Mediators from Factory

1. First Step is to setup the config file ([configuration](https://github.com/tcdt-lab/Automated-Gateways/wiki/Quick-Start#configuration-yaml-file)).

2. Second, You need to import Mediator:
```
import	"github.com/tcdt-lab/Automated-Gateways/relay/mediator"
```
3. Now you need to create a Mediator.Factory

```
var mediatorFactory mediator.MediatorFactory
```

4. Using the mediator factory, one can get access to the proper mediator  based on the needs.
```
//Mediator for interacting with PermittedNetwork Smart Contract
permittedNetwork, err := mediatorFactory.CreatePermittedNetworkMediator(mediator.HYPERLEDGER_FABRIC_NETWROK_TYPE)

//Mediator for interacting with AccessibleNetwork Smart Contract
accessibleNetwrokMediator, err := mediatorFactory.CreateAccessibleNetworkMediator(mediator.HYPERLEDGER_FABRIC_NETWROK_TYPE)

//Mediator for interacting with permittedMethods Smart Contract
permittedMethodsMediator, err := mediatorFactory.CreatePermittedMethodsMediator(mediator.HYPERLEDGER_FABRIC_NETWROK_TYPE)
```
5. After getting the proper mediator, One can get access to the methods each of these mediators provide.

## Permitted Network Mediator
The methods developed for this mediator are:

* CreatePermittedNetwork

| Input    | Desc |
| -------- | ------- |
| networkName  | Name of the Network    |
| IP | the IP of the permitted network     |
| address    | the URL of the permitted network. The permitted network will be authenticated with this URL, thus it should match the host name of the certificate  permitted network uses to connect to the gRPC server   |
| companyName    | name of the  company  owning the permitted network |

* RemovePermittedNetwork

| Input    | Desc |
| -------- | ------- |
| id  | id of the targeted network    |

* UpdatePermittedNetwork

| Input    | Desc |
| -------- | ------- |
| id  | id of the network we want to update   |
| networkName  | Name of the Network    |
| IP | the IP of the permitted network     |
| address    | the URL of the permitted network. The permitted network will be authenticated with this URL, thus it should match the host name of the certificate  permitted network uses to connect to the gRPC server   |
| companyName    | name of the  company  owning the permitted network |

* GetPermittedNetwork

| Input    | Desc |
| -------- | ------- |
| id  | id of the network we want to query   |

* GetAllPermittedNetworksByAddress

| Input    | Desc |
| -------- | ------- |
| address  | address of the network we want to query   |

* GetPermittedNetworkByIndexAndAddress
In case of having multiple permitted network registered by the same address

| Input    | Desc |
| -------- | ------- |
| startIndex  | start index |
| endIndex | end index    |
| address    | address of the network we want to query   |

* PermittedNetworkExists

| Input    | Desc |
| -------- | ------- |
| id  | id of the network we want to check   |

## Accessible Network Mediator

* CreateAccessibleNetwork

| Input    | Desc |
| -------- | ------- |
| networkName  | Name of the Network    |
| IP | the IP of the permitted network     |
| address    | the URL of the accessible network.   |
| companyName    | name of the  company  owning the permitted network |

* RemoveAccessibleNetwork

| Input    | Desc |
| -------- | ------- |
| id  | id of the network we want to remove   |

* UpdateAccessibleNetwork

| Input    | Desc |
| -------- | ------- |
| id  | id of the network we want to update   |
| networkName  | Name of the Network    |
| IP | the IP of the permitted network     |
| address    | the URL of the accessible network.   |
| companyName    | name of the  company  owning the permitted network |

* GetAccessibleNetwork

| Input    | Desc |
| -------- | ------- |
| id  | id of the network we want to query   |


* GetAllAccessibleNetworksByAddress

| Input    | Desc |
| -------- | ------- |
| address  | address of the network we want to query   |

* AccessibleNetworkExists
| Input    | Desc |
| -------- | ------- |
| id  | id of the network we want to query   |

## Permitted Method Mediator

* AddPermittedMethod

| Input    | Desc |
| -------- | ------- |
| permittedNetworkId  | The Id of the network taht hosts the method  |
| permittedMethodName | name of the method. It should be the exact of the name on the smart contract  |
| chaincode    | the name of the chaincode  |
| channel    | the name of the channel|
| inputArgs    | types of the inputs   |
| outputArgs    | ntype of the output |

here is a sample of arguments

```
"Args":[ "PermittedNetwork_koosha-hp.com_1", "AddTwoNumbers","do_addition", "myChannel","[  \"int\", \"int\" ]","int"]}'
```

* PermittedMethodExists

| Input    | Desc |
| -------- | ------- |
| Id  | The Id of the method |

* GetPermittedMethod

| Input    | Desc |
| -------- | ------- |
| permittedMethodId  | The Id of the method |

* GetPermittedMethodsByIndexAndNetworkId
Getting all permitted methods of a network

| Input    | Desc |
| -------- | ------- |
| startIndex  | start index |
| endIndex | end index    |
| permittedNetworkId    | id of the network we want to query its methods   |

* GetPermittedMethodsByNetworkId

| Input    | Desc |
| -------- | ------- |
| permittedMethodId  | The Id of the method |

* RemovePermittedMethod

| Input    | Desc |
| -------- | ------- |
| id  | The Id of the method |

* UpdatePermittedMethod

| Input    | Desc |
| -------- | ------- |
| id  | The Id of the method |
| permittedMethodName | name of the method. It should be the exact of the name on the smart contract  |
| chaincode    | the name of the chaincode  |
| channel    | the name of the channel|
| inputArgs    | types of the inputs   |
| outputArgs    | ntype of the output |

* InvokePermittedMethod

| Input    | Desc |
| -------- | ------- |
| name | name of the method. It should be the exact of the name on the smart contract  |
| chaincode    | the name of the chaincode  |
| channel    | the name of the channel|
| inputArgs    | types of the inputs   |


## An example

here is a sample complete sample of getting proper mediator and call an API using it:
```
        var mediatorFactory mediator.MediatorFactory

	permittedNetwork, err := mediatorFactory.CreatePermittedNetworkMediator(mediator.HYPERLEDGER_FABRIC_NETWROK_TYPE)
	if err != nil {
		panic(err)
	}
	permittedNt, err := permittedNetwork.GetAllPermittedNetworksByAddress("localhost")

	for _, v := range permittedNt {
		println(v.NetworkName)
	}
```


# Calling services on the other blockchains

In order to call services on the other blockchains we can use _mediator.IopMediator_.
In the code first we define a mediator.IopMediator, and then we call methods.

```
var iopMediator mediator.IopMediator
iopMediator.InvokeAccessibleMethod("NetID", "name", "chaincode", "channel", "inputArgs", "output")
```
These are the methods that we can have access to:

* GetSelfInformationOnOutsideNetworks
I f you want to invoke a method, you should first know the methods you have access to. In order to get the list of the methods you have access to, you need to have your information registered on the target network.

| Input    | Desc |
| -------- | ------- |
| outsiderNetworkId | Id of the network you want to get service from  |
| address    | the address of the network. You should send your own address |

* GetAccessibleMethodsList 

| Input    | Desc |
| -------- | ------- |
| outsiderNetworkId | Id of the network you want to get service from  |
| networkId    | your own network Id registered on the target blockchain|

* InvokeAccessibleMethod

| Input    | Desc |
| -------- | ------- |
| outsiderNetworkId | Id of the network you want to get service from  |
| name    | name of the method on the targeted blockchain. It should be the exact of the name on the smart contract  |
| chaincode    | the name of the chaincode on targeted blockchain|
| channel    | the name of the channel on targeted blockchain  |
| inputArgs    | input arguments (here you send the actual value arguments)|
| output    | output arguments |

There are three methods on the IopMediator ,( _ReturnPermittedNetworkInfo, ReturnPermittedMethodList, InvokePermittedMethod _ ). They are written to be used by the gRPC server. To have these funtionalities we highly recommend you to use PermittedNetworkMediator and PermittedMethodsMediator to have more flexibility.