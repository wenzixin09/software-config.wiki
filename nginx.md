https和nginx

https://www.infinisign.com/faq/incomplete-ssl-certificate-chain-causes-browser-untrustworthy

 1. 下载 nginx 
    wget http://nginx.org/download/nginx-1.15.9.tar.gz
 2. 下载 lua
    wget http://luajit.org/download/LuaJIT-2.0.2.tar.gz

    make install PREFIX=/usr/local/LuaJIT

    export LUAJIT_LIB=/usr/local/LuaJIT/lib

    export LUAJIT_INC=/usr/local/LuaJIT/include/luajit-2.0


auto/configure --with-cc=cl --builddir=objs --prefix= 
--conf-path=conf/nginx.conf --pid-path=logs/nginx.pid 
--http-log-path=logs/access.log --error-log-path=logs/error.log 
--sbin-path=nginx.exe --http-client-body-temp-path=temp/client_body_temp 
--http-proxy-temp-path=temp/proxy_temp 
--http-fastcgi-temp-path=temp/fastcgi_temp 
--with-cc-opt=-DFD_SETSIZE=1024 
--with-select_module --with-http_ssl_module --with-ipv6 
--with-pcre=objs/lib/pcre-8.42 
--with-zlib=objs/lib/zlib-1.2.11 --with-openssl=objs/lib/openssl-1.0.1s 
--add-module=objs/lib/lua-nginx-module-0.10.13
 --add-module=objs/lib/ngx_devel_kit-0.3.1rc1