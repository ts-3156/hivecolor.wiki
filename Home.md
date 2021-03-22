## Deploy with cap

```sh
be cap production deploy
```

## Update SSL Certificate

```sh
certbot certonly --nginx
```

Outdated:

```sh
sudo certbot-auto certonly --webroot -w /var/www/hivecolor/current/public -d hivecolor.com --email [email] --debug
sudo service nginx restart
```