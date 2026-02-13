# Project 102 - Apache + Nginx

This repo keeps the Apache and Nginx configs and the Apache default page used in the EC2 setup.

## Live ports
- Apache: http://3.80.220.179
- Nginx: http://3.80.220.179:8080

## EC2 notes
- Apache serves the Ubuntu default page at /var/www/html/index.html.
- Nginx listens on port 8080 and serves its own content from /var/www/nginx.
- Ensure the EC2 Security Group allows inbound TCP 80 and 8080 from your IP.

## Files
- apache/000-default.conf
- nginx/default.conf
- web/apache-index.html
- web/nginx-index.html

## Useful commands
```bash
sudo cp /usr/share/apache2/default-site/index.html /var/www/html/index.html
sudo sed -i 's/listen 80 default_server;/listen 8080 default_server;/g; s/listen \[::\]:80 default_server;/listen [::]:8080 default_server;/g; s/listen 80;/listen 8080;/g; s/listen \[::\]:80;/listen [::]:8080;/g' /etc/nginx/sites-available/default
sudo sed -i 's#root /var/www/html;#root /var/www/nginx;#' /etc/nginx/sites-available/default
sudo mkdir -p /var/www/nginx
echo '<h1>Nginx OK - Proyecto 102</h1>' | sudo tee /var/www/nginx/index.html
sudo nginx -t
sudo systemctl restart nginx
```
