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



