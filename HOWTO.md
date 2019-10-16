## node-red-contrib-eufy-home

This project contains a simple node-red node for controlling [Anker Eufy](https://www.eufylife.com/products/variant/smart-plug/T1201121) smart plugs and switches. More info on node-red can be found [here](https://nodered.org/).

### Usage

To use this node-red node, install it via the node-red Manage Palette interface.  Once installed, a new node will become available under the Output section of the node palette.

Once installed, the eufy-home node can be dragged into any flow and connected to other nodes.  To configure the node:
* Double click on the eufy-home node
* On the dialog that appears, enter the username and password of the EufyHome account that was used to install the smart plug or switch
* In addition, enter the name of the smart plug or switch that should be controlled by this node.  Note: the name must match exactly
* Close the dialog by clicking Done to save the changes

Once the flow is completed and deployed, the eufy-home node will attempt to login as the specified user, and attempt to find a matching device.  If a matching device is found, the eufy-home node will show a green status of "Found matching device".  If there is not a match, open the node configuration again, and double check the name of the device to be controlled.

In order to control a given smart plug or switch, the eufy-home node must be delivered a payload of either "on" or "off" in order to switch on/off the given device.


