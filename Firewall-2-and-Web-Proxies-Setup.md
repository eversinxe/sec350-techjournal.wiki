# Firewall 2 and Web Proxies Lab

## Logging Denied traffic on fw01

- Default denied traffic logs are stored at the kern facility.
- To see these logs, we must set up the syslog to send kern logs
- Enter enable mode on fw01

    - `set system syslog host 172.16.200.10 facility kern level debug`

- Commit and save
- Make sure to delete and re-add the remote-syslog index


## Allow NTP traffic through fw01

- Enter enable mode on fw01

- This allows time to be synced with the external clocks

        set firewall name DMZ-to-WAN rule 20 action accept
        set firewall name DMZ-to-WAN rule 20 destination address 172.16.50.3
        set firewall name DMZ-to-WAN rule 20 destination port 123
        set firewall name DMZ-to-WAN rule 20 protocol udp
        set firewall name DMZ-to-WAN rule 20 description "Allow web01 access to NTP services"

- Allow established connections from the WAN to the DMZ

        set firewall name WAN-to-DMZ rule 1 action accept
        set firewall name WAN-to-DMZ rule 1 state established enable


## Setting up proxy01

- Put proxy01 on the DMZ network
- Set up the standard sudoer user
- Set up the hostname to proxy01-david
- Set the IP to 172.16.50.4/29
- Set up rsyslog to go to 172.16.200.10
    - Create the file /etc/rsyslog.d/sec350.conf
    - The file should have one line
        - `user.notice @172.16.200.10`


### Allowing proxy01 to initiate http traffic through the WAN

- This is a temporary step, so that we can get software packages on proxy01

        set firewall name DMZ-to-WAN rule 10
        set firewall name DMZ-to-WAN rule 10 action accept
        set firewall name DMZ-to-WAN rule 10 source address 172.16.50.4
        set firewall name DMZ-to-WAN rule 10 protocol tcp
        set firewall name DMZ-to-WAN rule 10 destination port 80

- Commit and save


### Install and enable squid

- Install squid with yum
    - `sudo yum -y install squid`
- Enable and restart the squid service
- Add squid to the firewall

        sudo firewall-cmd --add-service=squid --permanent
        sudo firewall-cmd --reload

- Edit the `/etc/squid/squid.conf` to have these lines

        access_log syslog:local7.info
        acl dmz src 172.16.50.0/29
        acl lan src 172.16.150.0/24
        acl centos dstdomain .centos.org 
        acl uvm dstdomain .uvm.org
        http_access deny uvm
        http_access allow lan
        http_access allow dmz centos

- Make sure to comment out the lines that say

        http_access allow localnet
        http_accesss allow localhost

- These allow all traffic, and if not configured correctly blocking is bypassed.
- Restart the squid service
- Add these lines to the /etc/rsyslog.d/sec350.conf file

        authpriv.* @172.16.200.10
        local7.info @172.16.200.10

- Restart rsyslog


### Adding firewall rules to allow the LAN to access the proxy server

- Add a rule to allow outgoing traffic for the proxy

        set firewall name LAN-to-DMZ rule 20 action accept
        set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.4
        set firewall name LAN-to-DMZ rule 20 destination port 3128
        set firewall name LAN-to-DMZ rule 20 protocol tcp
        set firewall name LAN-to-DMZ rule 20 description "Access the Proxy server"

- Commit and save


### Adding firewall rules to allow the proxy server to exit the DMZ

- Remove the previously-created rule to add functionality to install squid
    - `delete firewall name DMZ-to-WAN rule 10`
- Add a rule to allow outgoing traffic for the proxy

        set firewall name DMZ-to-WAN rule 10 action accept
        set firewall name DMZ-to-WAN rule 10 source address 172.16.50.4
        set firewall name DMZ-to-WAN rule 10 protocol tcp
        set firewall name DMZ-to-WAN rule 10 description "Proxy outbound"

- Commit and save



