wget -P /home/site https://raw.githubusercontent.com/et3399/nginx-default/main/default

cp /home/site/default /etc/nginx/sites-enabled/default ; service nginx restart
