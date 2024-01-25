
The foundation of our setup comprises three Virtual Private Servers (VPSs), all of which run the Ubuntu Server operating system. On each of these VPSs, we operate a separate instance of Hyperledger Fabric. Within each Hyperledger Fabric network, there are three distinct organizations: two peer organizations and one orderer organization. Every peer organization is equipped with two peer nodes and one Certificate Authority (CA). The orderer organization is composed of three orderer nodes and utilizes the RAFT consensus mechanism.

An aspect that sets our infrastructure apart is our approach to managing networks and containers. We've chosen to deploy each organization on a separate Docker daemon. Although this adds a layer of complexity, it enables us to achieve a more accurate simulation of real-world scenarios given the limitations of our available VPSs and overall infrastructure resources.

![Blank diagram (1)](https://github.com/tcdt-lab/Automated-Gateways/assets/83594673/43d7cafe-f14d-4007-ae6a-1de1b783c558)


 
