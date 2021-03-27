Pertama generate key

`ssh-keygen -t rsa -b 4096`

`cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys`

edit sshd_config

`nano /etc/ssh/sshd_config`

setting permitrootlogin jadi without-password

`PermitRootLogin without-password`

uncomment authorizedkeysfile

`AuthorizedKeysFile      .ssh/authorized_keys .ssh/authorized_keys2`

restart service ssh

`service sshd restart` 

download ~/.ssh/id_rsa


di windows client export ke format putty
#
`puttygen nama_id_rsa -o nama_id_rsa.ppk`


oke done



