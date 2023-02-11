* When I checked for ARP entries, I found none
* After assigning IP addresses and netmasks to all of the computers, there were no ARP entries. I suspect this is because I have not connected the network yet
* When looking at the MAC Address table, it goes in order of VLAN, MAC Address, Type, and Ports
* All PCs could ping each other
* In order to access the MAC table, you must go to the switch and then select CLI. If the input looks like switch>, you must type enable. If it looks like switch(config)#, you must type exit to go back to basic mode. Once you get to swtich#, type in show mac-table-address
* In this lab we learned how to set up a basic network and how to access the MAC table to prove everything was connected and working.
