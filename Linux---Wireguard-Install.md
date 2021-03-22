WireGuard adalah a point-to-point VPN .Client akan memforward seluruh trafiknya melalui tunnel terenkripsi ke server .Server akan menerapkan NAT(network access translation) ke trafik client sehingga hal itu akan terlihat client browsing menggunakan ip server.

Script mendukung baik IPv4 maupun IPv6

`curl -O https://raw.githubusercontent.com/angristan/wireguard-install/master/wireguard-install.sh`

`chmod +x wireguard-install.sh`

`./wireguard-install.sh`



* Support OS
*     Ubuntu >= 16.04
*     Debian 10
*     Fedora
*     CentOS
*     Arch Linux
