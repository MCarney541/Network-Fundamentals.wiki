When creating VLANs, go to CLI, type en, config, vlan #, name ____, exit out
When configuring an access port go to CLI, type en, config, terminal fastEthernet 0/#, switchport mode access, switchport access vlan #, exit out.
When configuring a trunk port, you can go to the switch, go to the GigabyteEthernet and then switch the tab left of VLAN to "Trunk"
Side note: switches connect through Cross Over connections so when doing that, use the GigabyteEthernet tabs you set to trunk if you havent already.