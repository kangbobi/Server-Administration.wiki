//nginx multiple user and site

nano /etc/php/7.4/fpm/pool.d/site1.conf

//////////////////->site1.conf

[site1]
user = site1
group = site1
listen = /var/run/php7.4-fpm-site1.sock
listen.owner = www-data
listen.group = www-data
php_admin_value[disable_functions] = exec,passthru,shell_exec,system
php_admin_flag[allow_url_fopen] = off
pm = dynamic
pm.max_children = 5
pm.start_servers = 2
pm.min_spare_servers = 1
pm.max_spare_servers = 3
chdir = /


////////////////////


nano /etc/nginx/sites-available/site1

////////////////////->site1

server {
    listen 80;

    root /var/www/site1;
    index index.php index.html index.htm;

    server_name site1.id;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass unix:/var/run/php7.4-fpm-site1.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}



sudo ln -s /etc/nginx/sites-available/site1 /etc/nginx/sites-enabled/site1