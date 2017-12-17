The NGINX is used as a reverse proxy in order to rewrite some Parity responses and generally have a better connection management. Because our rewrite script needs [Lua](http://www.lua.org/), we use a popular [Openresty](openresty.org) distribution.

1. Install Openresty on Ubuntu
```
$ wget -qO - https://openresty.org/package/pubkey.gpg | sudo apt-key add -
$ sudo apt-get -y install software-properties-common
$ sudo add-apt-repository -y "deb http://openresty.org/package/ubuntu $(lsb_release -sc) main"
$ sudo apt-get update
$ sudo apt-get install --no-install-recommends openresty
```
