* From the main router, the IP address configurations are for the switches which means that you go 192.168.x.1
* Since the IP address from the router is 192.168.x.1, whichever branch the selected computer is from, you should put that as the default gateway because it is the default gateway to the internet
* Since the PC is a branch of the router, whatever the IP address is that branched out to the PC's, you need to do 192.168.WhateverThisOctetWasForThatBranch.x (increment past 1 since 1 is already for the router)
* Sniffers work by becoming a branch in the network where the data must pass through where it then records every single packet being sent
* In this lab we set up a network in order to ping 2 computers without instruction on how to set up the IP addresses.