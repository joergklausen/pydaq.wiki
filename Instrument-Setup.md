## Static networking
1. If the instruments are to be connected directly to the controlling computer, setup **static IP addresses" in the range allowed by the configuration of your computer. 
2. Connect the instrument(s) to the computer using a switch and regular LAN cables.
3. Open a terminal on your computer and test the connection with

    `$ ping <ip address>`

## Dynamic networking
1. If the both the instruments and the controlling computer are connected to a router with DHCP capability, the instruments should still be configured with **static IP addresses** to be able to address them consistently. In this case, the DHCP server on the router should be configured to reserved a specific IP address range for the instruments.