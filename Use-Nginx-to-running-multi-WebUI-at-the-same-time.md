Disable altWebUI options, then use the below nginx config.

```nginx
server {
  server_name qb-old.example.com;

  location / {
    include proxy_params;
    proxy_pass http://localhost:8080;
  }
}

server {
  server_name qb-web.example.com;

  location / {
    root /var/www/qb-web/public/;
  }

  location /api/ {
    include proxy_params;
    proxy_pass http://localhost:8080;
  }
}
```