### Nginx Setup

### this is /etc/nginx/sites-available/pedidos

### xxxxxxxxxxxx Install xxxxxxxxxxxxxxxxxxxxx

sudo add-apt-repository ppa:nginx/stable

sudo apt-get update

sudo apt-get install nginx

copy this file into /etc/nginx/sites-available/pedidos

cd /etc/nginx/sites-enabled

sudo ln -s /etc/nginx/sites-available/pedidos pedidos

mkdir /opt/www/pedidos

give it 755 rights

chmod 755 -R /opt/www

remove => rm /etc/nginx/sites-enabled/default

sudo service nginx restart
### xxxxxxxxxxxx   end   xxxxxxxxxxxxxxxxxxxxx
