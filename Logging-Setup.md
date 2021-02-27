# Logging

New configuration for rsyslog on log01. Log structure on log01 is similar to 

    $ /var/log/remote_syslog/$host/$YYYY.$MM.$DD.$service.log

web01 /etc/rsyslog.d/sec350.conf

    $ user.notice    @172.16.50.5
    $ authpriv.*     @172.16.50.5

May want to add auth.* @172.16.50.5 if needed.

fw01 syslog:

    $ set system syslog host 172.16.50.5 facility authpriv level all
    $ set system syslog host 172.16.50.5 facility auth level all

Specifically set auth in addition to authpriv in order to show sshd authentication logs, particularly to differentiate between RSA logins and password logins.

Splunk executables are located in /opt/splunk/bin, and running the splunk file located there allows you to control the splunk daemon (instead of systemctl).

fw01 enable ssh

    $ set service ssh listen-address 10.0.17.150