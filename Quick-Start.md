Currently Automated-Gateways library only supports hyperledger fabric. 
# Prerequisites
`Go version 1.20.+`
`Hyperledger Fabric Version 2.5+`

To install Go programming language please check [here.](https://go.dev/doc/install)

It is highly recommended to first run your code with hyperledger fabric test net and after becoming comfortable, install production level hyperledger fabric and work with it. 


To install hyperledger fabric test net check [here](https://hyperledger-fabric.readthedocs.io/en/latest/test_network.html).

To install production-level hyperledger fabric  check [here](https://hyperledger-fabric.readthedocs.io/en/latest/deployment_guide_overview.html).
# Installing Chaincodes
The chaincodes for hyperledger fabric are located in the smartcontracts folder. They are all written in go language.
## Installing Permitted Network Management Chaincode
The related file located in the smartcontracts folder with the name permitted-network-management-contarct. 
for  installing on test net you can run the command below in test-network folder in [fabric samples.](https://github.com/hyperledger/fabric-samples/tree/main/test-network).

```
./network.sh deployCC -ccn permitted_net[chaincode-name] -ccp [your-address]/Automated-Gateways/smartcontracts/permitted-network-management-contarct -ccl go -ccs 1
```

after installing the smart contract just run the InitLedger method with this command:
```
peer chaincode invoke -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" -C [channel_name] -n [chaincode_name] --peerAddresses localhost:7051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt" --peerAddresses localhost:9051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt" -c '{"function":"InitLedger","Args":[]}'
```

## Installing Permitted Methods Management Chaincode
The related file located in the smartcontracts folder with the name permitted_methods_contract. 
for  installing on test net you can run the command below in test-network folder in [fabric samples.](https://github.com/hyperledger/fabric-samples/tree/main/test-network).

```
./network.sh deployCC -ccn [chaincode-name] -ccp [your-address]/Automated-Gateways/smartcontracts/permitted_methods_contract -ccl go -ccs 1
```

after installing the smart contract just run the InitLedger method with this command:
```
peer chaincode invoke -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" -C [channel_name] -n [chaincode_name] --peerAddresses localhost:7051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt" --peerAddresses localhost:9051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt" -c '{"function":"InitLedger","Args":[]}'
```

## Installing Accessible Netwrok Managment Chaincode
accessible-netwrok-managment-contract 
The related file located in the smartcontracts folder with the name permitted_methods_contract. 
for  installing on test net you can run the command below in test-network folder in [fabric samples.](https://github.com/hyperledger/fabric-samples/tree/main/test-network).

```
./network.sh deployCC -ccn [chaincode-name] -ccp [your-address]/Automated-Gateways/smartcontracts/accessible-netwrok-managment-contract -ccl go -ccs 1
```

after installing the smart contract just run the InitLedger method with this command:
```
peer chaincode invoke -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" -C [channel_name] -n [chaincode_name] --peerAddresses localhost:7051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt" --peerAddresses localhost:9051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt" -c '{"function":"InitLedger","Args":[]}'
```

## Installing on Production Level Hyperledger Fabric
For installing the smart contracts on production-level Hyperledger Fabric follow [this](https://hyperledger-fabric.readthedocs.io/en/latest/deploy_chaincode.html) .
# Adding Library to a Project
First step is to create a go project. 
Go to your desired folder(let's call it mymodule) and run this command:
```
go mod init mymodule
```
this command will create a go module for you and the outout is a go.mod file, in which you can add your project dependencies.(more info about go.mod [here](https://go.dev/doc/modules/gomod-ref)).

In order to get the Automated-Gateway module run, add the requirement below to your go mod file.

```
require github.com/tcdt-lab/Automated-Gateways/relay v1.0.9
```

Thereafter, create your main.go file. Copy and paste the codes below:

``` 
package main
import (
        "github.com/tcdt-lab/Automated-Gateways/relay/configs"

	"github.com/tcdt-lab/Automated-Gateways/relay/starter")

func main() {

	configs.YamlAddress = "[YAML_FILE_ADDRESS]/config.yaml"
	//starter.StartIopServer() use this to start IOP server 
        // starter.StartIopCLI() use this to start IOP CLI 

}
```

Then run these commands:
```
go get .

go mod tidy
```
Download the sample yaml file and change it based on your system from [here ](https://github.com/tcdt-lab/Automated-Gateways/blob/main/relay/cmd/config.yaml), change the address for yaml in the code.
and finally by running :
```
go run yourfilename.go
```
you would be able to see the CLI, and the output would be like image below:


![Screenshot from 2024-01-24 16-24-44](https://github.com/tcdt-lab/Automated-Gateways/assets/83594673/c37c9374-9bc0-491b-94a3-69119b48495e)

## Configuration yaml file
The config file has two main sections, one for configuration needed for gRPC server and client (as they are dependent on certificate-based authentication). The next section is the configuration needed to connect a library tot he host blockchain network.

### gRPC Configs
The first configuration needed for gRPC connection is the root certificate of CA which can be configured like below:
```
#CERTIFICATE AUTHORITY (FOR gRPC SERVER)
ca:
  # The path to the certificate authority
  cert_path: /home/koosha/Desktop/Automated-Gateways/relay/certs/ca-cert.pem 
```

the second needed part of configuration is for gRPC server. It contains items like:
* the address of issued certificate for server
* the address of private key issued for the server
* the port on which server will be run

here is an example of the configuration:
```
#SERVER CONFIGURATION
server:
  # The port on which the server is listening
  port: 50051
  # Server certificate
  cert_path: /home/koosha/Desktop/Automated-Gateways/relay/certs/server-cert.pem
  # Server private key
  key_path: /home/koosha/Desktop/Automated-Gateways/relay/certs/server-key.pem
```

The last part is the configuration needed for connecting the library to the host blockchain. For each blockchain a different set of configuration is needed. As  currently we just support hyperledger fabric, here is the configuration needed for connecting the library to it:

* a name for the platform we want to connect to.
* msp id (more info about mspID [here](https://hyperledger-fabric.readthedocs.io/en/latest/msp.html))
* certificate issued for the user
* private key issued for a user
* tls root certificate
* peer endpoint address
* gateway address
* name of the channels policy chaincodes are installed on
* name of the policy chaincodes (some may change the name during installation)

here is a sample of configuration needed for the blockchian connection:
```
platform:
  hyperledger:
    name: Local_HyperledgerFabric_2.5.3
    msp_id: Org1MSP
    cert_path: /home/koosha/Desktop/Automated-Gateways/relay/internal/onchain/chain_certs/user_cert.pem
    key_path: /home/koosha/Desktop/Automated-Gateways/relay/internal/onchain/chain_certs/user_key.pem
    tls_cert_path: /home/koosha/Desktop/Automated-Gateways/relay/internal/onchain/chain_certs/ca.crt
    peer_endpoint: localhost:7051
    gateway_peer: peer0.org1.example.com
    accessible_network_channel_name : mychannel
    accessible_network_chaincode_name : accessible_net
    permitted_network_channel_name : mychannel
    permitted_network_chaincode_name : permitted_net
    permitted_method_channel_name : mychannel
    permitted_method_chaincode_name : permitted_method

```

finally [here](https://github.com/tcdt-lab/Automated-Gateways/blob/main/relay/cmd/config.yaml) is a sample of the complete config file.