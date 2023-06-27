Pertama generate key

#ubuntu 22
`ssh-keygen -t ecdsa -b 521`

#ubuntu 20 kebawah

`ssh-keygen -t rsa -b 4096`

#ubuntu 20 kebawah
`cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys`

#ubuntu 22
`cat ~/.ssh/id_ecdsa.pub >> ~/.ssh/authorized_keys`

edit sshd_config

`nano /etc/ssh/sshd_config`

setting permitrootlogin jadi without-password

`PermitRootLogin prohibit-password`
set password autentication to menonaktifkan login using plain text password
`PasswordAuthentication no`

uncomment authorizedkeysfile

`AuthorizedKeysFile      .ssh/authorized_keys .ssh/authorized_keys2`

restart service ssh

`service sshd restart` 

download ~/.ssh/id_rsa


di windows client export ke format putty
#
`puttygen nama_id_rsa -o nama_id_rsa.ppk`


oke done



