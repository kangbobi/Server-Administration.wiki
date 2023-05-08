
//ubuntu

`#add-apt-repository ppa:certbot/certbot`

`#apt update`

`#apt install certbot`

//windows


`https://github.com/certbot/certbot/releases/latest/download/certbot-beta-installer-win_amd64_signed.exe`


//untuk apache

`#apt install python-certbot-apache`

//untuk nginx

`#apt install python-certbot-nginx`

`certbot --apache -d contoh.com -d www.contoh.com`

//dns cheleng

`sudo certbot certonly --manual --preferred-challenges dns -d "*.DOMAIN"`



