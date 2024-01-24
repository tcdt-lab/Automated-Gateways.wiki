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

`./network.sh deployCC -ccn permitted_net[chaincode-name] -ccp [your-address]/Automated-Gateways/smartcontracts/permitted-network-management-contarct -ccl go -ccs 1`

after installing the smart contract just run the InitLedger method with this command:
`peer chaincode invoke -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" -C [channel_name] -n [chaincode_name] --peerAddresses localhost:7051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt" --peerAddresses localhost:9051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt" -c '{"function":"InitLedger","Args":[]}'`

## Installing Permitted Methods Management Chaincode
The related file located in the smartcontracts folder with the name permitted_methods_contract. 
for  installing on test net you can run the command below in test-network folder in [fabric samples.](https://github.com/hyperledger/fabric-samples/tree/main/test-network).

`./network.sh deployCC -ccn [chaincode-name] -ccp [your-address]/Automated-Gateways/smartcontracts/permitted_methods_contract -ccl go -ccs 1`

after installing the smart contract just run the InitLedger method with this command:
`peer chaincode invoke -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" -C [channel_name] -n [chaincode_name] --peerAddresses localhost:7051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt" --peerAddresses localhost:9051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt" -c '{"function":"InitLedger","Args":[]}'`

## Installing Accessible Netwrok Managment Chaincode
accessible-netwrok-managment-contract 
The related file located in the smartcontracts folder with the name permitted_methods_contract. 
for  installing on test net you can run the command below in test-network folder in [fabric samples.](https://github.com/hyperledger/fabric-samples/tree/main/test-network).

`./network.sh deployCC -ccn [chaincode-name] -ccp [your-address]/Automated-Gateways/smartcontracts/accessible-netwrok-managment-contract -ccl go -ccs 1`

after installing the smart contract just run the InitLedger method with this command:
`peer chaincode invoke -o localhost:7050 --ordererTLSHostnameOverride orderer.example.com --tls --cafile "${PWD}/organizations/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem" -C [channel_name] -n [chaincode_name] --peerAddresses localhost:7051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org1.example.com/peers/peer0.org1.example.com/tls/ca.crt" --peerAddresses localhost:9051 --tlsRootCertFiles "${PWD}/organizations/peerOrganizations/org2.example.com/peers/peer0.org2.example.com/tls/ca.crt" -c '{"function":"InitLedger","Args":[]}'`

## Installing on Production Level Hyperledger Fabric
For installing the smart contracts on production-level Hyperledger Fabric follow [this](https://hyperledger-fabric.readthedocs.io/en/latest/deploy_chaincode.html) .
# Adding Library to a Project
## Configuring the yaml File
## Running the Code