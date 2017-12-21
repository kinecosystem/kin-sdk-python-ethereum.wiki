The NGINX configuration below was created for the following purposes:
- possibility to hijack or override Parity replies (`eth_gasPrice` and `eth_getTransactionCount` are overriden at the moment)
- creating a status handler that can be accessed using GET (Parity only handles POST)
- better connection management by using keepalives and upstream connection pool

### Custom Gas Price
Gas price request from the client is hijacked and a custom value is returned instead. To change the returned value, look for `-- SET GAS PRICE HERE` in the config below.

### Status Handler
A synthetic GET `/status` handler was created, that is proxied as `eth_syncing` request to Parity.

Put the following into `/usr/local/openresty/nginx/conf/nginx.conf`:

```
worker_processes auto;

events {
    worker_connections 1024;
}

http {
    # https://t37.net/nginx-optimization-understanding-sendfile-tcp_nodelay-and-tcp_nopush.html
    sendfile        on;
    tcp_nopush      on;
    tcp_nodelay     on;

    keepalive_timeout   65;
    keepalive_requests  100000;

    upstream parity {
        server localhost:8545;
        keepalive 10; # connection pool
    }

    server {
        listen 80 default_server;
        listen [::]:80 default_server ipv6only=on;

        location /status {
            proxy_pass              http://parity/;
            proxy_method            POST;
            proxy_http_version      1.1;
            proxy_set_header        Content-Type "application/json";
            proxy_set_header        Content-Length 60;
            proxy_set_body          "{\"jsonrpc\":\"2.0\",\"method\":\"eth_syncing\",\"params\":[],\"id\":73}";
            proxy_redirect          off;
            proxy_buffering         off;
        }

        location / {
            #auth_basic "Restricted access to this site";
            #auth_basic_user_file /etc/nginx/protected.htpasswd;

            access_by_lua_block {
                -- SET GAS PRICE HERE
                local gas_price = 20 * 10^9
                local gas_price_hex = string.format("%x", gas_price)

                ngx.req.read_body()

                if ngx.re.match(ngx.var.request_body, "eth_gasPrice") then
                    local m = ngx.re.match(ngx.var.request_body, '"id":(\\d+)')
                    local id = m[1]
                    local response = string.format('{"jsonrpc":"2.0","result":"0x%x","id":%d}', gas_price, id)
                    ngx.header["content-type"] = "application/json"
                    ngx.say(response)
                    return
                elseif ngx.re.match(ngx.var.request_body, "eth_getTransactionCount") then
                    if ngx.re.match(ngx.var.request_body, "pending") then
                        local m = ngx.re.match(ngx.var.request_body, '"id":\\s*(\\d+)')
                        local id = m[1]
                        m = ngx.re.match(ngx.var.request_body, '\\["(\\w+)"')
                        local address = m[1]
                        local newbody = string.format('{"jsonrpc":"2.0","method":"parity_nextNonce","params":["%s"],"id":%d}', address, id)
                        ngx.req.set_body_data(newbody)
                    end
                end
            }

            # Proxy to parity node
            proxy_pass http://parity;

            # proxy config
            proxy_redirect          off;
            proxy_buffering         off;

            # make sure http keepalives are enabled for upstream connections
            proxy_http_version      1.1;
            proxy_set_header        Connection "";
        }
    }
}
```