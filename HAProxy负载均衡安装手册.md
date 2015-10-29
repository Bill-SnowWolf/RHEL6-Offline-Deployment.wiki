# HA Proxy

此手册是实用HAProxy做为负载均衡，安装在其中一台应用服务器上。

我们假设负载均衡（应用服务器1）地址为192.168.1.1

应用服务器2地址为192.168.1.2

我们部署HAProxy在应用服务器1上，以下所有操作都在服务器1上



### 1. 安装HAProxy

``` bash
# setup
$ wget http://www.muug.mb.ca/pub/centos/6.7/os/x86_64/Packages/setup-2.8.14-20.el6_4.1.noarch.rpm
$ rpm -Uhv setup-2.8.14-20.el6_4.1.noarch.rpm

# 下载HAProxy
$ wget http://mirror.esecuredata.com/centos/6.7/updates/x86_64/Packages/haproxy-1.5.4-2.el6_7.1.x86_64.rpm
$ rpm -ihv haproxy-1.5.4-2.el6_7.1.x86_64.rpm
```



### 2. 配置 HA Proxy

首先我们需要修改Nginx的地址从80改为81：

``` bash
# default.conf

# Upstream for Unicorn's socket
upstream hy-app {
  # 连接服务器和Socket
  server unix:/tmp/unicorn.huanyu.sock;
}

# 服务器设置
server {
  # Serve localhost:81
  listen 81;
  server_name localhost;

  # 程序根目录
  root /var/www/huanyu/public;

  # 默认载入文件
  try_files $uri/index.html $uri @hy-app;

  # 连接Upstream和服务器
  location @hy-app {
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header Host $http_host;
      proxy_redirect off;
      proxy_pass http://hy-app;
  }

  # 其他默认设置
  error_page 500 502 503 504 /500.html;
  client_max_body_size 4G;
  keepalive_timeout 10;
}
```



重启nginx

`service nginx restart`



修改HAProxy配置文档

``` bash
# 打开文件：
$ vim /etc/haproxy/haproxy.cfg

# 在defaults下，修改为：
defaults
    mode                    http
    log                     global
    option                  httplog
    option                  dontlognull
    option http-server-close
    option forwardfor       except 127.0.0.0/8
    option                  redispatch
    retries                 3
    timeout http-request    30s
    timeout queue           86400
    timeout connect         86400
    timeout client          86400
    timeout server          86400
    timeout http-keep-alive 30s
    timeout check           30s
    maxconn                 50000

# 在这个文档最后设置负载均衡
# 默认可能看起来是: frontend main *:5000, backend static, backend app
# 修改为：
frontend main *:5000
    bind 192.168.1.1:80 # 这个是负载均衡服务器地址
    reqadd X-Forwarded-Proto:\ http
    default_backend app

backend app 192.168.1.1:80 # 负载均衡IP地址
    mode http
    balance roundrobin
    server 192.168.1.1 192.168.1.1:81 check #这里是应用服务器1地址
    server 192.168.1.2 192.168.1.2:80 check 
    # 这里可以输入更多的服务器地址
```



设置HAProxy 自动启动

``` bash
# 在以上修改完成后，重启HAProxy
$ service haproxy restart

# 设置自动启动
$ chkconfig haproxy on
```



打开HAProxy 的防火墙 （假设端口80已经打开）

``` bash
# 修改/etc/sysconfig/iptables
# 加入一下做为第一个条件
-A INPUT -m state --state NEW -p tcp --dport 514 -j ACCEPT
```



到此为止，负载均衡就成功部署在应用服务器1上了



### 测试

1. 访问192.168.1.1可以成功打开网页
2. 关闭防火墙后，访问192.168.1.1:81可以访问网页（说明应用服务器实际运行在端口81）
3. 打开防火墙后，访问192.168.1.1:81不可以访问
