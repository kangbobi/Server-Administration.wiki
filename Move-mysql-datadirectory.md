service mariadb stop


#duplicate mysqldata to new directory

rsync -av /var/lib/mysql /home/mysql/data/


edit /etc/my.cnf or /etc/my.cnf.d/server.cnf

add this lines under [mysqld]

`[mysqld]`

`datadir=/home/mysql/data/mysql`

`log-error=/var/log/mysqld.log`

`socket=/home/mysql/data/mysql/mysql.sock`




edit file /usr/lib/systemd/system/mariadb.service

#allow mysql to access home directories

change `ProtectHome=true` to `ProtectHome=false`

#refresh daemon after change

run `systemctl daemon-reload`


give acces to mysql user

`chown -R mysql:mysql /home/mysql/data/mysql`

`chmod -R 0755 /home/mysql/data/mysql`

#link mysql.sock to /var/lib
`ln -s /home/mysql/data/mysql/mysql.sock /var/lib/mysql/`

run

`service mariadb start`