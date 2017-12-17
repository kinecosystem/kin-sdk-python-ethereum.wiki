The NGINX is used as a reverse proxy in order to rewrite some Parity responses and generally have a better connection management. Because our rewrite script needs [Lua](http://www.lua.org/), we use a popular [Openresty](openresty.org) distribution.

1. Install Openresty on Ubuntu
```bash
$ wget -qO - https://openresty.org/package/pubkey.gpg | sudo apt-key add -
$ sudo apt-get -y install software-properties-common
$ sudo add-apt-repository -y "deb http://openresty.org/package/ubuntu $(lsb_release -sc) main"
$ sudo apt-get update
$ sudo apt-get install --no-install-recommends openresty
```
Openresty is now installed in `/usr/local/openresty`

2. Create a [systemd service file](nginx-systemd-service-file)

3. Create an [NGINX configuration file](nginx-configuration)

4. Enable the service to start on boot:
```bash
systemctl enable nginx.service
```

6. Start the service:
```bash
$ sudo systemctl start nginx
```

7. Check the logs:
```bash
$ journalctl -f -u nginx
```
