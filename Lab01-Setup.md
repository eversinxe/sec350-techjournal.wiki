# Routing and DMZ Lab setup

## Configuring rw01

rw01 is a Linux system based upon Ubuntu (xubuntu) that will be used to test your firewall defenses. Find the Virtual machine's settings and ensure that your system is on the correct network.

**Adduser a new sudo user and set host name :**

    # adduser jacob
    # passwd jacob
    # usermod -aG sudo jacob
    # hostnamectl set-hostname rw01-jacob

Configure network: 

    # nmtui
    # ip address (10.0.17.18/24)
    # gateway (10.0.17.2)
    # dns server (10.0.17.2)

Using the web browser connect to champlain.edu

## Configuring basic routing on fw01

vyOS is a fully functional but console based network appliance.  Today we are going to deal with it as a router, saving firewall functionality for another class.  Your job will be to join fw01’s three network interfaces to the appropriate networks and provide routing and NAT service to clients residing on those networks.

Adjust the network adapter settings so that they look like this.  Pay particular attention to the mapping of the Network Adapter to the named interface.
![image](https://user-images.githubusercontent.com/45649109/106505184-f055ed80-6495-11eb-8ff9-7bb814748a79.png)

Configure, Commit, Save and Exit … Learn this!
VyOS configuration is very similar to Cisco.  Changes are made to the running configuration by entering “configure” mode.  These changes are applied to the running configuration via “commit”.  The changes persist after reload only if you “save” them.  You leave configuration mode via the “exit” command.

**Setting the Hostname:**

    # configure
    # set system host-name fw1-jacob
    # commit
    # save
    # exit

Repeat exit until you get to a login prompt. Then you should see your new hostname, so go ahead and log in back to configure.

**Interface Assignment**

Note: First, check if eth0 is configured with a dhcp. If it is, then you will need to run the delete command as seen below to delete the DHCP configuration. If there is no dhcp configuration, then you do not & can skip it. This should be done for eth0 (only), & should not need it for other interfaces that you just added.

    # delete interfaces ethernet eth0 address dhcp 
    # set interfaces ethernet eth0 address 10.0.17.118/24
    # set interfaces ethernet eth1 address 172.16.50.2/29
    # set interfaces ethernet eth2 address 172.16.150.2/24
    # commit
    # save

Should always set a description on each interface. 

    # configure
    # set interfaces ethernet eth0 description SEC350-WAN
    # set interfaces ethernet eth1 description JACOB-DMZ
    # set interfaces ethernet eth2 description JACOB-LAN
    # commit 
    # save
    # exit

## Gateway and DNS

The SEC350-WAN interface on fw01 needs to be informed on how to get out to the internet.  We will set both the default gateway and DNS server to the SEC350-Gateway Firewall at 10.0.17.2.

    # set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
    # set system name [PRESS TAB AFTER THIS COMMAND]
    # set system name-server 10.0.17.2
    # commit 
    # save
make sure you have successful ping:

    # ping -c1 google.com

## Configuring web01

Web01 is a CentOS Web Server that should be placed on the DMZ Network with the IP Address of 172.16.50.3/29.  Ensure web01’s network adapter is on the SEC350-DMZ Network.

![image](https://user-images.githubusercontent.com/45649109/106506499-d0bfc480-6497-11eb-8066-195d09816b06.png)

**Set the IP address and hostname **

    # nmtui

![image](https://user-images.githubusercontent.com/45649109/106506835-3f048700-6498-11eb-95ab-24869ab37e63.png)

**Add a sudo user **

    # adduser jacob
    # passwd jacob
    # usermod -aG wheel jacob

## Configuring fw01 for NAT and DNS forwarding on fw01

    # configure
    # set nat source rule 10 description "NAT FROM DMZ TO WAN"
    # set nat source rule 10 outbound-interface eth0
    # set nat source rule 10 source address 172.16.50.0/29
    # set nat source rule 10 translation address masquerade
    # commit 
    # save

![image](https://user-images.githubusercontent.com/45649109/106507425-07e2a580-6499-11eb-93e9-e68dce98d229.png)

On web01, you should now be able to ping by IP address, but not hostname yet:

    # ping 8.8.8.8

## Configuring fw01 for DNS forwarding 

Tell fw1 to forward DNS requests from the DMZ interface.

    3 configure
    # set service dns forwarding listen-address 172.16.50.2
    # set service dns forwarding allow-from 172.16.50.0/29
    # commit
    # save

You should now be able to ping by hostname from web01.

    # ping -c1 google.com

## Configuring log01

Configure log01 with an IP address ending in .5.  Make sure log01 is on the DMZ network.

    # nmtui

![image](https://user-images.githubusercontent.com/45649109/106507992-d0c0c400-6499-11eb-8cfd-ad258641c43a.png)

## Configuring httpd on web01

Figure out how to Install (if not already installed for you), enable and start httpd:

    # sudo yum update httpd
    # sudo yum install httpd 
    # sudo systemctl enable httpd
    # sudo systemctl start httpd

## Configuring firewall on web01

Figure out how to add either the ports (80,443 TCP) or services (http, https) required for your http server.  The sample below shows that the http and https services are allowed permanently through the firewalld firewall:

    # firewall-cmd --zone=public --add-port=80/tcp --permanent
    # firewall-cmd --zone=public --add-port=443/tcp --permanent
    # firewall-cmd --reload

## Testing httpd on web01 from rw01

w01's default gateway is 10.0.17.2, we need to tell it that any address in your DMZ should route via your firewall’s WAN interface.  We do this with a static route on rw01.  Remember, your IP address will not be the same as the following illustration, so refer to your WAN assignment.  In this case, we are saying that anything addressed to the 172.16.50.0/29 network will go through the 10.0.17.1XX router.

![image](https://user-images.githubusercontent.com/45649109/106508849-d9fe6080-649a-11eb-8b6a-413feec7ff12.png)

Make sure to restart your network through the gui or from a privileged terminal command.

## Configuring rsyslog services on log01

log01 will be receiving syslog traffic from fw01 and web01.  Figure out how to allow UDP and TCP 514 for syslog traffic permanently.

    # firewall-cmd --zone=public --add-port=514/udp --permanent
    # firewall-cmd --zone=public --add-port=514/tcp --permanent
    # firewall-cmd --reload

On log01, the /etc/rsyslog.conf file needs to be modified to receive syslog messages over ports 514 tcp and udp.  Uncomment the appropriate lines (see below) and restart the rsyslog service.

    # Provides UDP syslog reception
    $ ModLoad imudp
    $ UDPServerRun 514

    # Provides TCP syslog reception
    $ ModLoad imtcp
    $ InputTCPServerRun 514

You can check to see if rsyslog is listening appropriately to these ports

    # sudo netstat -tupan | grep 514

## Configuring rsyslog client on web01

Create the following file: /etc/rsyslog.d/sec350.conf and restart rsyslog on web01

![image](https://user-images.githubusercontent.com/45649109/106509424-9bb57100-649b-11eb-994b-5fbda45fdc98.png)

the line in sec350.conf means:
user=syslog facility
notice=syslog priority
@=UDP, @@ means TCP, so we are only going to send UDP
172.16.50.5=Remote Syslog Server
