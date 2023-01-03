wget -P /home/site https://raw.githubusercontent.com/et3399/nginx-default/main/default

cp /home/site/default /etc/nginx/sites-available/default ; service nginx restart
