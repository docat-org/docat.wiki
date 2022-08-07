# HTTP Basic Auth

You might want to protect the API endpoint or the 
entire site with HTTP Basic Auth.

## Option 1
Run you docker container behind a reverse proxy,
where you can implement any type of authentication.

## Option 2
Configure the NGINX inside the docker image.

Create your `htpasswd` file. And a custom `default.conf` NGINX config.

Example (`default.conf`):
```
upstream python_backend {
    server 127.0.0.1:5000;
}

server {
    listen 80 default_server;
    listen [::]:80 default_server;

    auth_basic           "Administrator’s Area";
    auth_basic_user_file htpasswd;

    root /var/www/html;

    # Add index.php to the list if you are using PHP
    index index.html index.htm index.nginx-debian.html;

    server_name _;

    location /doc {
        root /var/docat;
        autoindex on;
        autoindex_format json;
    }

    location /api {
        client_max_body_size 100M;
        proxy_pass http://python_backend;
    }

    location / {
    }
}
```

Now these files can be mounted into the correct location.

Example:
```
...
  --volume /home/l33tname/git/github/docat-test/nginx/default.conf:/etc/nginx/http.d/default.conf \
  --volume /home/l33tname/git/github/docat-test/nginx/htpasswd:/etc/nginx/htpasswd \
...
```