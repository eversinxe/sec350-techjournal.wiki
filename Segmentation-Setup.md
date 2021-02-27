# Segmentation

### wks1

- IP: 172.16.150.50/24

Gateway + DNS: 172.16.150.2 Creating local account (since windows wants everything to be with a Microsoft account these days):

    $ New-LocalUser -Name alex-adm -PasswordNeverExpires
    $ Add-LocalGroupMember -Name "Administrators" -Member "azimmerman"


### fw01

    $ set nat source rule 15 description "NAT FROM LAN to WAN"
    $ set nat source rule 15 outbound-interface eth0
    $ set nat source rule 15 source address 172.16.150.0/24
    $ set nat source rule 15 translation address masquerade
    $ set service dns forwarding listen-address 172.16.150.2
    $ set service dns forwarding allow-from 172.16.150.0/24


fw-mgmt

    # delete interfaces ethernet eth0 address dhcp
    # set interfaces ethernet eth0 description SEC350-LAN
    # set interfaces ethernet eth0 address 172.16.150.3/24
    # set interfaces ethernet eth1 description SEC350-MGMT
    # set interfaces ethernet eth1 address 172.16.200.2/28
    # set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
    # set system name-server 172.16.150.2
    # set nat source rule 10 description "NAT FROM MGMT to LAN"
    # set nat source rule 10 outbound-interface eth0
    # set nat source rule 10 source address 172.16.200.0/28
    # set nat source rule 10 translation address masquerade
    # set service dns forwarding listen-address 172.16.200.2
    # set service dns forwarding allow-from 172.16.200.0/28


## Moving log1 to the management subnet


### Log1

- IP: 172.16.200.10
- Gateway+DNS: 172.16.200.2

web01 /etc/rsyslog.d/sec350.conf

    $ user.notice @172.16.200.10
    $ authpriv.*  @172.16.200.10

via: `sed -i 's/172\.16\.50\.5/172.16.200.10/g' sec350.conf`


fw01 (also replicate syslog on fw-mgmt)

    # delete system syslog host 172.16.50.5
    # set system syslog host 172.16.200.10 facility auth level all
    # set system syslog host 172.16.200.10 facility authpriv level all

To get other devices to talk to log1, on fw01:

    # set protocols static route 172.16.200.0/28 next-hop 172.16.150.3


### Misc

Fix `/dev/ttyS0: not a tty` flooding agetty.log:

    # delete system console
    # commit
    # save

That's it. If you want, save ttytest before running this, and load in the old config with load /config/ttytest.

