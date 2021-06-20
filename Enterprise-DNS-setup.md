# Enterprise DNS

## Setting up DNS Server on mgmt01

- Select Add roles and features

- Hit Next until you get to the Server Roles menu

- Select DNS Server

- Finish the install


## Creating Zones

- Open the DNS Manager

- Right Click on your DNS Server

- Select configure DNS Server

- Select Create a forward lookup zone

- Select This server maintains the zone

- Set the zone name to sec350.local

- Set the zone file to sec350.local.dns

- Do not allow dynamic updates

- Set the forwarder to fw01's LAN interface


## Creating DNS Entries

- Enter the sec350.local zone and create a new DNS entry

- Select an A level record

- Input hostname and IP


## Create a Reverse Lookup Zone

- Select New Zone

- Select Primary

- Select IPv4 Reverse Lookup Zone

- Set the Network ID to 172.16.200.

- Leave the settings at default and run through the wizard until the end.


## Setting up fw01

- We have to set up forwarding for fw01 so it will send packets to the dns server

- On fw01, input these

        set service dns forwarding allow-from 172.16.50.0/29
        set service dns forwarding allow-from 172.16.150.0/24
        set service dns forwarding listen-address 172.16.50.2
        set service dns forwarding listen-address 172.16.150.2
        set service dns forwarding domain 200.16.172.in-addr.arpa server 172.16.200.11
        set service dns forwarding domain 50.16.172.in-addr.arpa server 172.16.200.11
        set service dns forwarding domain 150.16.172.in-addr.arpa server 172.16.200.11

- Commit and save

- As long as show service dns shows the forwarding and listen addresses correctly, you just need to input

        set service dns forwarding domain 200.16.172.in-addr.arpa server 172.16.200.11
        set service dns forwarding domain 50.16.172.in-addr.arpa server 172.16.200.11
        set service dns forwarding domain 150.16.172.in-addr.arpa server 172.16.200.11

- Repeat this for the 172.16.150. network


## Setting up fw-mgmt

- We have to set up forwarding for fw01 so it will send packets to the dns server

- On fw-mgmt input these

        set service dns forwarding allow-from 172.16.200.0/28
        set service dns forwarding listen-address 172.16.200.2
        set service dns forwarding domain sec350.local server 172.16.200.11
        set service dns forwarding domain 200.16.172.in-addr.arpa server 172.16.200.11
        set service dns forwarding domain 50.16.172.in-addr.arpa server 172.16.200.11
        set service dns forwarding domain 150.16.172.in-addr.arpa server 172.16.200.11

- Commit and save

- As long as show service dns shows the forwarding and listen address correctly, you just need to input

        set service dns forwarding domain 200.16.172.in-addr.arpa server 172.16.200.11
        set service dns forwarding domain 50.16.172.in-addr.arpa server 172.16.200.11
        set service dns forwarding domain 150.16.172.in-addr.arpa server 172.16.200.11


## fw-mgmt rules

- No nslookups will work from the outside yet, as you cannot get in from the outside of the mgmt network to inside with a DNS request.

- nslookups from servers inside of the mgmt network should succeed.

- Create a new firewall rule

        set firewall name LAN-to-MGMT rule 30 description "Allows DNS requests in"
        set firewall name LAN-to-MGMT rule 30 action accept
        set firewall name LAN-to-MGMT rule 30 protocol tcp_udp
        set firewall name LAN-to-MGMT rule 30 destination address 172.16.200.11
        set firewall name LAN-to-MGMT rule 30 destination port 53
        set firewall name LAN-to-MGMT rule 30 source address 172.16.150.2


## Changing rsyslog to rely on DNS

- You have to change these settings on proxy01 and web01

- Replace the IPs in /etc/rsyslog.d/sec350.conf with the appropriate names

- Restart rsyslog


## Allowing SSH through to DMZ from LAN

- This is on fw01

        set firewall name LAN-to-DMZ rule 30 description "Allows SSH through"
        set firewall name LAN-to-DMZ rule 30 action accept
        set firewall name LAN-to-DMZ rule 30 destination address 172.16.50.3
        set firewall name LAN-to-DMZ rule 30 destination port 22
        set firewall name LAN-to-DMZ rule 30 protocol tcp
        set firewall name LAN-to-DMZ rule 30 source address 172.16.200.11

- Commit and save