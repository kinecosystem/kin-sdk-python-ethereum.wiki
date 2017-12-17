# Install and Configure NGINX Proxy

The NGINX is used as a reverse proxy in order to rewrite some Parity responses and generally have a better connection management. Because our rewrite script uses Lua, we use a popular [Openresty](openresty.org) distribution.