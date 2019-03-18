# Nginx反向代理设置

```shell
server {
        server_name git.ezappx.com;
        listen 80;
        location / {
                proxy_pass http://localhost:3000;
        }
}

server {
        server_name cdn.ezappx.com;
        listen 80;
        location / {
                root /home/ing/cdn/;
                autoindex on;
                add_header 'Access-Control-Allow-Origin' '*';
        }
}

server {
        server_name www.ezappx.com;
        listen 80;
        location / {
                proxy_pass http://localhost:8080;
        }
}

```