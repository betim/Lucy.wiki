If you happen to have nginx as your main server, here's a handy configuration to use with your newly created Lucy app:

```
worker_processes  1;

error_log  logs/error.log;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    upstream lucy {
        server 0.0.0.0:8080;
    }

    server {
        listen       80;

        location / {
            proxy_pass http://lucy;
        }
    }
}
```

See http://nginx.org/en/docs/ if you want to setup nginx static file serving.