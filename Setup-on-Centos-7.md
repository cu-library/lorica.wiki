* Create a new linux user called `lorica`.
* Download the `lorica` executable to `/opt/lorica/`
* Create a new file, `lorica`, in `/etc/sysconfig/`:
```
LORICA_ACCESSID="youraccessid"
LORICA_ALLOWEDORIGINS="http://ares.myuni.edu;https://ares.myuni.edu"
LORICA_SECRETKEY="yoursecretkey"
```
* Create a new file, `lorica.service`, in `/etc/systemd/system/`:
```
[Unit]
Description=Lorica Summon API Proxy

[Service]
ExecStart=/opt/lorica/lorica
EnvironmentFile=-/etc/sysconfig/lorica
User=lorica
Group=lorica

[Install]
WantedBy=multi-user.target
```

* Turn on the `lorica` service. 
* Create nginx config, `lorica.conf`, in `/etc/nginx/conf.d/`:

```
limit_req_zone $binary_remote_addr zone=one:10m rate=60r/m;

server {

    listen 80;

    server_name _;

    location / {
        limit_req zone=one burst=5;
        proxy_pass http://127.0.0.1:8877;
        proxy_set_header Connection close;
    }
}

```