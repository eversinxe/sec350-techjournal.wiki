# Routing and DMZ Lab setup

## Configuring rw01

rw01 is a Linux system based upon Ubuntu (xubuntu) that will be used to test your firewall defenses. Find the Virtual machine's settings and ensure that your system is on the correct network.

- Adduser a new sudo user and set host name :

    adduser jacob

    passwd jacob

    usermod -aG sudo jacob
    
    hostnamectl set-hostname rw01-jacob



