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

    # set firewall name DMZ-to-WAN rule 20 action accept
    # set firewall name DMZ-to-WAN rule 20 destination address 172.16.50.3
    # set firewall name DMZ-to-WAN rule 20 destination port 123
    # set firewall name DMZ-to-WAN rule 20 protocol udp
    # set firewall name DMZ-to-WAN rule 20 description "Allow web01 access to NTP services"

- Allow established connections from the WAN to the DMZ