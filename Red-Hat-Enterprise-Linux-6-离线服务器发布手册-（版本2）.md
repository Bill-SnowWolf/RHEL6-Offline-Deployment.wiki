### 前置说明
本安装基于Red Hat Enterprise Linux 6 安装。安装方案适用于离线安装。如果需要离线安装，请先下载所需要的安装包，拷贝到系统中，从上到下依序安装。
个别rpm包可能已经安装但是版本过低，推荐使用`rpm -q *.rpm`进行查看当前版本。如果已经安装但是版本过低，请使用`rpm -U -ihv *.rpm`进行安装。

# 开发者工具
## 安装 autoconf 

```
# m4
# 注：系统如果已经安装，这步骤就不需要
$ wget ftp://rpmfind.net/linux/sourceforge/f/fu/fuduntu-el/el6/current/UNSTABLE/SRPMS/m4-1.4.14-1.el6.src.rpm
$ rpm -ihv m4-1.4.14-1.el6.src.rpm

# autoconf
$ wget http://mirror.csclub.uwaterloo.ca/centos/6.7/os/x86_64/Packages/autoconf-2.63-5.1.el6.noarch.rpm
$ rpm -ihv autoconf-2.63-5.1.el6.noarch.rpm
```

## 安装 automake

``` bash
# automake
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/automake-1.11.1-4.el6.noarch.rpm
$ rpm -ihv automake-1.11.1-4.el6.noarch.rpm
```


## 安装 gcc

Reference: https://gcc.gnu.org/install/index.html

#### cloog-ppl

```
# ppl
$ wget ftp://rpmfind.net/linux/centos/6.7/os/x86_64/Packages/ppl-0.10.2-11.el6.x86_64.rpm
$ rpm -ihv ppl-0.10.2-11.el6.x86_64.rpm

# cloog-ppl
$ wget ftp://rpmfind.net/linux/centos/6.7/os/x86_64/Packages/cloog-ppl-0.15.7-1.2.el6.x86_64.rpm
$ rpm -ihv cloog-ppl-0.15.7-1.2.el6.x86_64.rpm
```
#### cpp

```
# mpfr
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/mpfr-2.4.1-6.el6.x86_64.rpm
$ rpm -ihv mpfr-2.4.1-6.el6.x86_64.rpm

# cpp
$ wget ftp://rpmfind.net/linux/centos/6.7/os/x86_64/Packages/cpp-4.4.7-16.el6.x86_64.rpm
$ rpm -ihv cpp-4.4.7-16.el6.x86_64.rpm
```

#### glibc-devel

```
# kernel-headers
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/kernel-headers-2.6.32-573.7.1.el6.x86_64.rpm
$ rpm -ihv kernel-headers-2.6.32-573.7.1.el6.x86_64.rpm

# 升级 glibc-common, glibc
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/glibc-common-2.12-1.166.el6_7.3.x86_64.rpm
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/glibc-2.12-1.166.el6_7.3.x86_64.rpm
$ rpm -U -ihv glibc-common-2.12-1.166.el6_7.3.x86_64.rpm glibc-2.12-1.166.el6_7.3.x86_64.rpm

# glibc-headers
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/glibc-headers-2.12-1.166.el6_7.3.x86_64.rpm
$ rpm -ihv glibc-headers-2.12-1.166.el6_7.3.x86_64.rpm

# glibc-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/glibc-devel-2.12-1.166.el6_7.3.x86_64.rpm
$ rpm -ihv glibc-devel-2.12-1.166.el6_7.3.x86_64.rpm
```

#### libgomp

```
# 升级 libgomp
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libgomp-4.4.7-16.el6.x86_64.rpm
$ rpm -U -ihv libgomp-4.4.7-16.el6.x86_64.rpm
```

#### libgcc
```
# 升级 libgcc
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libgcc-4.4.7-16.el6.x86_64.rpm
$ rpm -U -ihv libgcc-4.4.7-16.el6.x86_64.rpm
```

#### gcc

```
# gcc
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/gcc-4.4.7-16.el6.x86_64.rpm
$ rpm -ihv gcc-4.4.7-16.el6.x86_64.rpm
```




## Install gcc-c++

#### libstdc++

``` bash
# libstdc++
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libstdc++-4.4.7-16.el6.x86_64.rpm
$ rpm -U -ihv libstdc++-4.4.7-16.el6.x86_64.rpm

# libstdc++-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libstdc++-devel-4.4.7-16.el6.x86_64.rpm
$ rpm -ihv libstdc++-devel-4.4.7-16.el6.x86_64.rpm
```

#### gcc-c++

``` bash
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/gcc-c++-4.4.7-16.el6.x86_64.rpm
$ rpm -ihv gcc-c++-4.4.7-16.el6.x86_64.rpm
```


## NodeJS

``` bash
# 安装 NodeJS
$ wget https://rpm.nodesource.com/pub/el/6/x86_64/nodejs-0.10.40-1nodesource.el6.x86_64.rpm
$ rpm -ihv nodejs-0.10.40-1nodesource.el6.x86_64.rpm
```




# 从RVM安装Ruby 2.2.2:

## 安装 RVM

``` bash
# 下载rvm tar安装包
$ curl -kSL https://github.com/rvm/rvm/tarball/stable -o rvm-stable.tar.gz

# 解压
$ mkdir rvm
$ cd rvm
$ tar --strip-components=1 -xzf ../rvm-stable.tar.gz

# 安装
$ ./install --auto-dotfiles

# 设置启动路径
$ source /usr/local/rvm/scripts/rvm
```


## 安装 Ruby, ruby gems and yaml


### 安装Ruby需要的库

``` bash
# 禁止rvm从在线下载安装包
$ rvm autolibs read-fail

# 查询需要的库
$ rvm requirements
```

#### Install zlib
``` bash
## Update & Install dependencies
# Update zlib
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/zlib-1.2.3-29.el6.x86_64.rpm
$ rpm -U -ihv zlib-1.2.3-29.el6.x86_64.rpm

# Install zlib-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/zlib-devel-1.2.3-29.el6.x86_64.rpm
$ rpm -ihv zlib-devel-1.2.3-29.el6.x86_64.rpm
```

#### openssl-devel

``` bash
## krb5 需要的包
# keyutils-libs
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/keyutils-libs-1.4-5.el6.x86_64.rpm
$ rpm -U -ihv keyutils-libs-1.4-5.el6.x86_64.rpm

# keyutils-libs-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/keyutils-libs-devel-1.4-5.el6.x86_64.rpm
$ rpm -ihv keyutils-libs-devel-1.4-5.el6.x86_64.rpm

# 更新 krb5-workstation & krb5-libs
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/krb5-workstation-1.10.3-42.el6.x86_64.rpm
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/krb5-libs-1.10.3-42.el6.x86_64.rpm
$ rpm -U -ihv krb5-workstation-1.10.3-42.el6.x86_64.rpm krb5-libs-1.10.3-42.el6.x86_64.rpm

# libcom_err
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libcom_err-1.41.12-22.el6.x86_64.rpm
$ rpm -U -ihv libcom_err-1.41.12-22.el6.x86_64.rpm

# libcom_err-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libcom_err-devel-1.41.12-22.el6.x86_64.rpm
$ rpm -ihv libcom_err-devel-1.41.12-22.el6.x86_64.rpm


# libselinux-utils & libselinx
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libselinux-utils-2.0.94-5.8.el6.x86_64.rpm
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libselinux-2.0.94-5.8.el6.x86_64.rpm
$ rpm -U -ihv libselinux-utils-2.0.94-5.8.el6.x86_64.rpm libselinux-2.0.94-5.8.el6.x86_64.rpm

# libsepol
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libsepol-2.0.41-4.el6.x86_64.rpm
$ rpm -U -ihv libsepol-2.0.41-4.el6.x86_64.rpm


# libsepol-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libsepol-devel-2.0.41-4.el6.x86_64.rpm
$ rpm -ihv libsepol-devel-2.0.41-4.el6.x86_64.rpm

# libselinux-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libselinux-devel-2.0.94-5.8.el6.x86_64.rpm
$ rpm -ihv libselinux-devel-2.0.94-5.8.el6.x86_64.rpm

# krb5-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/krb5-devel-1.10.3-42.el6.x86_64.rpm
$ rpm -ihv krb5-devel-1.10.3-42.el6.x86_64.rpm

# Update openssl
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/openssl-1.0.1e-42.el6.x86_64.rpm
$ rpm -U -ihv openssl-1.0.1e-42.el6.x86_64.rpm

# openssl-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/openssl-devel-1.0.1e-42.el6.x86_64.rpm
$ rpm -ihv openssl-devel-1.0.1e-42.el6.x86_64.rpm
```

#### libyaml-devel

``` bash
# libyaml
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libyaml-0.1.3-4.el6_6.x86_64.rpm
$ rpm -ihv libyaml-0.1.3-4.el6_6.x86_64.rpm

# libyaml-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libyaml-devel-0.1.3-4.el6_6.x86_64.rpm
$ rpm -ihv libyaml-devel-0.1.3-4.el6_6.x86_64.rpm
```

#### readline-devel

``` bash
# readline
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/readline-6.0-4.el6.x86_64.rpm
$ rpm -U -ihv readline-6.0-4.el6.x86_64.rpm


# ncurses
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/ncurses-5.7-4.20090207.el6.x86_64.rpm
$ rpm -U -ihv ncurses-5.7-4.20090207.el6.x86_64.rpm

# ncurses-base
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/ncurses-base-5.7-4.20090207.el6.x86_64.rpm
$ rpm -ihv ncurses-base-5.7-4.20090207.el6.x86_64.rpm

# ncurses-libs
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/ncurses-libs-5.7-4.20090207.el6.x86_64.rpm
$ rpm -Uihv ncurses-libs-5.7-4.20090207.el6.x86_64.rpm

# ncurses-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/ncurses-devel-5.7-4.20090207.el6.x86_64.rpm
$ rpm -ihv ncurses-devel-5.7-4.20090207.el6.x86_64.rpm

# readline-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/readline-devel-6.0-4.el6.x86_64.rpm
$ rpm -ihv readline-devel-6.0-4.el6.x86_64.rpm
```

#### libffi-devel

``` bash
# libffi
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libffi-3.0.5-3.2.el6.x86_64.rpm
$ rpm -Uihv libffi-3.0.5-3.2.el6.x86_64.rpm

# libffi-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libffi-devel-3.0.5-3.2.el6.x86_64.rpm
$ rpm -ihv libffi-devel-3.0.5-3.2.el6.x86_64.rpm
```

#### libtool 

``` bash
# libtool
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libtool-2.2.6-15.5.el6.x86_64.rpm
$ rpm -ihv libtool-2.2.6-15.5.el6.x86_64.rpm
```

#### bison

``` bash
# bison
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/bison-2.4.1-5.el6.x86_64.rpm
$ rpm -ihv bison-2.4.1-5.el6.x86_64.rpm
```

#### sqlite-devel

``` bash
# sqlite
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/sqlite-3.6.20-1.el6_7.2.x86_64.rpm
$ rpm -Uihv sqlite-3.6.20-1.el6_7.2.x86_64.rpm

# sqlite-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/sqlite-devel-3.6.20-1.el6_7.2.x86_64.rpm
$ rpm -ihv sqlite-devel-3.6.20-1.el6_7.2.x86_64.rpm
```

#### libxml2-devel

``` bash
# libxml2-python & libxml2
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libxml2-python-2.7.6-20.el6.x86_64.rpm
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libxml2-2.7.6-20.el6.x86_64.rpm

# 需要同时安装
$ rpm -U -ihv libxml2-python-2.7.6-20.el6.x86_64.rpm libxml2-2.7.6-20.el6.x86_64.rpm

# libxml2-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libxml2-devel-2.7.6-20.el6.x86_64.rpm
$ rpm -ihv libxml2-devel-2.7.6-20.el6.x86_64.rpm
```

#### libxslt-devel

``` bash
# Update libgcrypt
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libgcrypt-1.4.5-11.el6_4.x86_64.rpm
$ rpm -U -ihv libgcrypt-1.4.5-11.el6_4.x86_64.rpm

# Update libgpg-error
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libgpg-error-1.7-4.el6.x86_64.rpm
$ rpm -U -ihv libgpg-error-1.7-4.el6.x86_64.rpm

# Install libgpg-error-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libgpg-error-devel-1.7-4.el6.x86_64.rpm
$ rpm -ihv libgpg-error-devel-1.7-4.el6.x86_64.rpm


# Install libgcrypt-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libgcrypt-devel-1.4.5-11.el6_4.x86_64.rpm
$ rpm -ihv libgcrypt-devel-1.4.5-11.el6_4.x86_64.rpm

# Install libxslt
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libxslt-1.1.26-2.el6_3.1.x86_64.rpm
$ rpm -ihv libxslt-1.1.26-2.el6_3.1.x86_64.rpm

# Install libxslt-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libxslt-devel-1.1.26-2.el6_3.1.x86_64.rpm
$ rpm -ihv libxslt-devel-1.1.26-2.el6_3.1.x86_64.rpm
```





## 安装 Ruby 2.2.2

``` bash
# 清理
# 备注: /usr/local/rvm 是rvm安装路径，每个系统有可能不一样，根据情况自行替换
$ echo "" > /usr/local/rvm/gemsets/default.gems
$ echo "" > /usr/local/rvm/gemsets/global.gems

# 拷贝文件到/usr/local/rvm/archives
$ cp ruby-2.2.2.tar.bz2 /usr/local/rvm/archives/
$ cp rubygems-2.4.6.tgz /usr/local/rvm/archives/
$ cp yaml-0.1.6.tar.gz /usr/local/rvm/archives/

# 安装 Ruby 2.2.2
$ rvm install 2.2.2 --rubygems 2.4.6

# 设置Ruby默认版本
$ rvm use 2.2.2 --default
```



## 安装 bundler

*bundler-*.gem会事先提供*

``` bash
$ gem install bundler --local path/to/bundler-*.gem	
```





## PostgreSQL

### 安装 PostgreSQL

``` bash
# postgresql-libs
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/postgresql-libs-8.4.20-3.el6_6.x86_64.rpm
$ rpm -ihv postgresql-libs-8.4.20-3.el6_6.x86_64.rpm

# postgresql
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/postgresql-8.4.20-3.el6_6.x86_64.rpm
$ rpm -ihv postgresql-8.4.20-3.el6_6.x86_64.rpm

# postgresql-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/postgresql-devel-8.4.20-3.el6_6.x86_64.rpm
$ rpm -ihv postgresql-devel-8.4.20-3.el6_6.x86_64.rpm

# postgresql-server
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/postgresql-server-8.4.20-3.el6_6.x86_64.rpm
$ rpm -ihv postgresql-server-8.4.20-3.el6_6.x86_64.rpm
```

### 本地配置 PostgreSQL

``` bash
# 初始化数据库
$ service postgresql initdb

# 启动postgresql
$ service postgresql start

# 让postgresql在系统启动的时候启动
$ chkconfig postgresql on

# 以Postgres用户登录数据库（或者其他管理PostgreSQL的用户）
$ sudo su -  postgres

# 进入 psql shell
$ psql

# 创建默认用于名和密码
postgres=# CREATE USER huanyu WITH PASSWORD ‘password’;

# 为Rails更新用户权限
postgres=# ALTER ROLE huanyu CREATEDB;

# 创建默认数据库
postgres=# CREATE DATABASE huanyu_production_database WITH OWNER huanyu;
> CREATE DATABASE

# 设置本地访问权限
# 修改pg_hba.conf. 在RHEL6中，文件位置在:
# /var/lib/pgsql/data/pg_hba.conf
$ vi /var/lib/pgsql/data/pg_hba.conf

# 在文件尾端加入以下代码
host all all 127.0.0.1/32 trust

# 保存文件
# 重新启动postgresql
$ service postgresql restart

```


# 导入源代码

``` bash
# 拷贝源代码到指定地点
# 比如： /var/www/huanyu
```

### 设置数据库
数据库设置在源代码`config/database.yml`中
```
$ cd /var/www/huanyu/config
$ cp database.default.yml database.yml
```

打开`database.yml`并编辑
```
# database.yml

production:
  adapter:  postgresql
  database: huanyu_production_database
  username: huanyu
  password: password
  port:     5432
  host:     localhost
```



## Bundle Install

``` bash
$ bundle install --local
```


# 设置Unicorn服务器

``` bash
# 拷贝unicorn设置文件
$ cd /var/www/huanyu/config
$ cp unicorn.default.rb unicorn.rb
```



根据以下内容修改unicorn.rb:

``` bash
# 源代码根文件目录
working_directory "/var/www/huanyu"

# Unicorn 进程 PID 文件路径
pid "/var/www/huanyu/pids/unicorn.pid"

# 日志路径
stderr_path "/var/www/huanyu/log/unicorn.log"
stdout_path "/var/www/huanyu/log/unicorn.log"

# Unicorn socket路径
listen "/tmp/unicorn.huanyu.sock"

# Unicorn workers 数量(一般每一核CPU可以对应一个worker)
worker_processes 2

# 服务器超时时间（秒）
timeout 30
```

修改完成之后，保存并退出


# 安装网络服务器 - Nginx

## 安装Nginx

``` bash
$ wget http://nginx.org/packages/rhel/6/x86_64/RPMS/nginx-1.8.0-1.el6.ngx.x86_64.rpm
$ rpm -ihv nginx-1.8.0-1.el6.ngx.x86_64.rpm

# 设置Nginx自动启动
$ chkconfig nginx 
```



## 配置Nginx

Nginx会生成默认设置文件：`default.conf`, 在`/etc/nginx/conf.d`.
打开并修改该文件

``` bash
# default.conf

# Upstream for Unicorn's socket
upstream hy-app {
  # 连接服务器和Socket
  server unix:/tmp/unicorn.huanyu.sock;
}

# 服务器设置
server {
  # Serve localhost:80
  listen 80;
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
结束之后，重启Nginx:

``` bash
$ sudo service nginx restart
```



## 配置iptables

``` bash
# 修改 /etc/sysconfig/iptables 文件
# 加入以下两条规则作为最先的两条规则
-A INPUT -m state --state NEW -p tcp --dport 80 -j ACCEPT
-A INPUT -m state --state NEW -p tcp --dport 443 -j ACCEPT

# 保存退出之后，重启iptables
$ service iptables start

# 修改 /etc/sysconfig/ip6tables 文件
# 加入以下两条规则作为最先的两条规则
-A INPUT -m state --state NEW -p tcp --dport 80 -j ACCEPT
-A INPUT -m state --state NEW -p tcp --dport 443 -j ACCEPT

# 保存退出之后，重启ip6tables
$ service ip6tables start
```

# 启动程序

``` bash
# 进入程序根目录
$ cd /var/www/huanyu

# 配置数据库
$ RAILS_ENV=production bundle exec rake db:migrate
$ RAILS_ENV=production bundle exec rake db:seed

# 预编译资源
$ RAILS_ENV=production bundle exec rake assets:precompile

# 启动Unicorn主进程
$ RAILS_ENV=production bundle exec unicorn -D -c config/unicorn.rb
```

到此，应用已经发布完成，可以使用了。