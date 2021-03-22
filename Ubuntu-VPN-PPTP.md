`apt-get install pptpd`

edit **/etc/pptpd.conf** and add the following lines:

`localip 10.0.0.1`

`remoteip 10.0.0.100-200`

adding users and passwords. Simply add them to **/etc/ppp/chap-secrets**

![PPTP](https://assets.digitalocean.com/articles/community/PPTP1.png)

**Add DNS servers to /etc/ppp/pptpd-options**



`ms-dns 8.8.8.8`

`ms-dns 8.8.4.4`

start PPTP daemon:

`service pptpd restart`

edit **/etc/sysctl.conf** FOR FORWARDING

`net.ipv4.ip_forward = 1`

**Create a NAT rule for iptables**

`iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE && iptables-save`

If you would also like your PPTP clients to talk to each other, add the following iptables rules:

`iptables --table nat --append POSTROUTING --out-interface ppp0 -j MASQUERADE`

`iptables -I INPUT -s 10.0.0.0/8 -i ppp0 -j ACCEPT`

`iptables --append FORWARD --in-interface eth0 -j ACCEPT`






