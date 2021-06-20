# Network Firewalls

## Ensuring ping connectivity between hosts

- rw01 can ping and browse to web01

- web01 can ping wks01

    - You may need to enable pings for wks01

- web01 can ping log01

- log01 can ping wks01 and web01


## Setting up Zones

- Run these commands

        set zone-policy zone WAN interface eth0
        set zone-policy zone DMZ interface eth1
        set zone-policy zone LAN interface eth2

- If you add a zone incorrectly, use this command.

        delete zone-policy zone (zone name) interface (interface name)

- Commit and save


## DMZ and WAN

### Setting up firewalls linking DMZ and WAN

- Run these commands
        
        set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
        set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN

- This sets up two firewalls called WAN-to-DMZ and DMZ-to-WAN

- Configure rules for the firewalls WAN-to-DMZ and DMZ-to-WAN

        set firewall name (firewall name) default-action drop
        set firewall name (firewall name) enable-default-log

- Commit and save


### Setting up http connections through fw01

- Create a rule
  
        set firewall name WAN-to-DMZ rule 10 action accept
        set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
        set firewall name WAN-to-DMZ rule 10 destination port 80
        set firewall name WAN-to-DMZ rule 10 protocol tcp
        set firewall name WAN-to-DMZ rule 10 description "Allow WAN access to web01 using HTTP"

- This only allows connections in, so we need a rule on DMZ-to-WAN to allow http connections out

        set firewall name DMZ-to-WAN rule 1 action accept
        set firewall name DMZ-to-WAN rule 1 state established enable


## DMZ and LAN

### Setting up firewalls linking DMZ and LAN

- Run these commands

        set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
        set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN

- This sets up two firewalls called LAN-to-DMZ and DMZ-to-LAN

- Configure rules for the firewalls LAN-to-DMZ and DMZ-to-LAN

        set firewall name (firewall name) default-action drop
        set firewall name (firewall name) enable-default-log

- Commit and save


### Setting a rule to allow logs through

- Run these commands

        set firewall name DMZ-to-LAN rule 10 action accept
        set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
        set firewall name DMZ-to-LAN rule 10 destination port 514
        set firewall name DMZ-to-LAN rule 10 protocol udp
        set firewall name DMZ-to-LAN rule 10 description "Allows rsyslog logs in"

- Commit and save

- UDP doesn't require a handshake, unlike TCP. This allows us to only have to configure one firewall rule


### Creating rules to allow http access

- Enter these commands

        set firewall name LAN-to-DMZ rule 10 action accept
        set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
        set firewall name LAN-to-DMZ rule 10 destination port 80
        set firewall name LAN-to-DMZ rule 10 protocol tcp
        set firewall name LAN-to-DMZ rule 10 description "Allows lan to dmz http connectivity"

- Set up a rule to allow established connections through the firewall

        set firewall name DMZ-to-WAN rule 1 action accept
        set firewall name DMZ-to-WAN rule 1 state established enable

- Commit and save


## LAN and WAN

### Setting up accessibility for the LAN network

- Run these commands

        set zone-policy zone WAN from LAN firewall name LAN-to-WAN
        set zone-policy zone LAN from WAN firewall name WAN-to-LAN

- This sets up two firewalls called LAN-to-WAN and WAN-to-LAN

- Configure rules for the firewalls LAN-to-WAN

        set firewall name LAN-to-WAN default-action drop
        set firewall name LAN-to-WAN enable-default-log

- Create a rule to accept all traffic going LAN to WAN

        set firewall name LAN-to-WAN rule 1 action accept

- Create a rule to accept all incoming traffic associated with an established connection

        set firewall name WAN-to-LAN rule 1 action accept
        set firewall name WAN-to-LAN rule 1 state established enable

- Commit and save


##Configuring FW-MGMT

### Setting up Zones

- Run these commands

        set zone-policy zone LAN interface eth0
        set zone-policy zone MGMT interface eth1

- Run these commands

        set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT
        set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN

- This sets up two firewalls called LAN-to-MGMT and MGMT-to-LAN

- Run these commands to enable logs to reach log01
        
        set firewall name LAN-to-MGMT rule 10 action accept
        set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10
        set firewall name LAN-to-MGMT rule 10 destination port 514
        set firewall name LAN-to-MGMT rule 10 protocol udp
        set firewall name LAN-to-MGMT rule 10 description "Allows rsyslog logs in"

- Create a rule to accept all incoming traffic associated with an established connection

        set firewall name LAN-to-MGMT rule 1 action accept
        set firewall name LAN-to-MGMT rule 1 state established enable

- Create a rule to allow pings to log01

        set firewall name LAN-to-MGMT rule 20 action accept
        set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10
        set firewall name LAN-to-MGMT rule 20 protocol icmp
        set firewall name LAN-to-MGMT rule 20 description "Allows icmp pings in"

- Create a firewall rule to allow MGMT network out unconditionally.

        set firewall name MGMT-to-LAN rule 1 action accept


