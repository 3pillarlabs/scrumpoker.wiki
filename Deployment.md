Work in progress, don't panic!

sudo apt-get install nginx

service nginx restart

server {
    listen 80;

    location /static {
        alias /home/ubuntu/scrumpoker/static;
    }


    location / {
        proxy_pass http://localhost:3000;
    }
}