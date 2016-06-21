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

## ImageMagick

### GConf2

```bash
# libIDL
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libIDL-0.8.13-2.1.el6.x86_64.rpm
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/libIDL-0.8.13-2.1.el6.x86_64.rpm
$rpm -ihv libIDL-0.8.13-2.1.el6.x86_64.rpm

# ORBit2
$ wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/ORBit2-2.14.17-5.el6.x86_64.rpm
$rpm -ihv ORBit2-2.14.17-5.el6.x86_64.rpm

# sgml-common
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/sgml-common-0.6.3-33.el6.noarch.rpm
$rpm -ihv sgml-common-0.6.3-33.el6.noarch.rpm

# GConf2
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/GConf2-2.28.0-6.el6.x86_64.rpm
$rpm -ihv GConf2-2.28.0-6.el6.x86_64.rpm
```



### OpenEXR-libs

```bash
# ilmbase
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/ilmbase-1.0.1-6.1.el6.x86_64.rpm
$rpm -ihv ilmbase-1.0.1-6.1.el6.x86_64.rpm

# OpenEXR-libs
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/OpenEXR-libs-1.6.1-8.1.el6.x86_64.rpm
$rpm -ihv OpenEXR-libs-1.6.1-8.1.el6.x86_64.rpm
```



### ghostscript

``` bash
# libfontenc
$ wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libfontenc-1.0.5-2.el6.x86_64.rpm
$ wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/libfontenc-1.1.2-3.el6.x86_64.rpm
$rpm -ihv libfontenc-1.0.5-2.el6.x86_64.rpm

# libxfont
$wget ftp://195.220.108.108/linux/centos/6.7/updates/x86_64/Packages/libXfont-1.4.5-5.el6_7.x86_64.rpm
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/libXfont-1.5.1-2.el6.x86_64.rpm
$rpm -ihv libXfont-1.4.5-5.el6_7.x86_64.rpm

# xorg-x11-font-utils
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/xorg-x11-font-utils-7.2-11.el6.x86_64.rpm
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/xorg-x11-font-utils-7.2-11.el6.x86_64.rpm
$rpm -ihv xorg-x11-font-utils-7.2-11.el6.x86_64.rpm

# ghostscript-fonts
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/ghostscript-fonts-5.50-23.2.el6.noarch.rpm
$rpm -ihv ghostscript-fonts-5.50-23.2.el6.noarch.rpm
##############################################

# libxcb
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libxcb-1.9.1-3.el6.x86_64.rpm
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/libxcb-1.11-2.el6.x86_64.rpm
$rpm -Uhv libxcb-1.9.1-3.el6.x86_64.rpm

# libX11-common
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libX11-common-1.6.0-6.el6.noarch.rpm
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/libX11-common-1.6.3-2.el6.noarch.rpm

# libX11
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/libX11-1.6.3-2.el6.x86_64.rpm
$rpm -Uhv libX11-common-1.6.0-6.el6.noarch.rpm libX11-1.6.0-6.el6.x86_64.rpm

# libXt
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libXt-1.1.4-6.1.el6.x86_64.rpm
$rpm -ihv libXt-1.1.4-6.1.el6.x86_64.rpm
##################################################

# libjpeg-turbo
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libjpeg-turbo-1.2.1-3.el6_5.x86_64.rpm
$rpm -Uhv libjpeg-turbo-1.2.1-3.el6_5.x86_64.rpm

# urw-fonts
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/urw-fonts-2.4-10.el6.noarch.rpm
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/urw-fonts-2.4-11.el6.noarch.rpm
$rpm -ihv urw-fonts-2.4-10.el6.noarch.rpm

# ghostscript
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/ghostscript-8.70-21.el6.x86_64.rpm
$rpm -ihv ghostscript-8.70-21.el6.x86_64.rpm
```



### libwmf

``` bash
# shared-mime-info
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/shared-mime-info-0.70-6.el6.x86_64.rpm
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/shared-mime-info-0.70-6.el6.x86_64.rpm
$rpm -ihv shared-mime-info-0.70-6.el6.x86_64.rpm
############

# atk
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/atk-1.30.0-1.el6.x86_64.rpm
$rpm -Uhv atk-1.30.0-1.el6.x86_64.rpm

# glib2
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/glib2-2.28.8-4.el6.x86_64.rpm
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/glib2-2.28.8-5.el6.x86_64.rpm
$rpm -Uhv glib2-2.28.8-4.el6.x86_64.rpm


# gtk2
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/gtk2-2.24.23-6.el6.x86_64.rpm
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/gtk2-2.24.23-8.el6.x86_64.rpm

# gdk-pixbuf2
$wget ftp://195.220.108.108/linux/centos/6.7/updates/x86_64/Packages/gdk-pixbuf2-2.24.1-6.el6_7.x86_64.rpm
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/gdk-pixbuf2-2.24.1-6.el6_7.x86_64.rpm
$rpm -Uhv gtk2-2.24.23-6.el6.x86_64.rpm gdk-pixbuf2-2.24.1-6.el6_7.x86_64.rpm
######################################

# libwmf-lite
$wget ftp://195.220.108.108/linux/centos/6.7/updates/x86_64/Packages/libwmf-lite-0.2.8.4-25.el6_7.x86_64.rpm
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/libwmf-lite-0.2.8.4-25.el6_7.x86_64.rpm
$rpm -ihv libwmf-lite-0.2.8.4-25.el6_7.x86_64.rpm

# libwmf
$wget ftp://195.220.108.108/linux/centos/6.7/updates/x86_64/Packages/libwmf-0.2.8.4-25.el6_7.x86_64.rpm
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/libwmf-0.2.8.4-25.el6_7.x86_64.rpm
$rpm -ihv libwmf-0.2.8.4-25.el6_7.x86_64.rpm
```



### librsvg2

``` bash
# libgsf
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libgsf-1.14.15-5.el6.x86_64.rpm
$rpm -ihv libgsf-1.14.15-5.el6.x86_64.rpm

# libcroco
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libcroco-0.6.2-5.el6.x86_64.rpm
$rpm -ihv libcroco-0.6.2-5.el6.x86_64.rpm

# librsvg2
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/librsvg2-2.26.0-14.el6.x86_64.rpm
$rpm -ihv librsvg2-2.26.0-14.el6.x86_64.rpm
```



### libtool-ltdl

``` bash
# libtool-ltdl
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libtool-ltdl-2.2.6-15.5.el6.x86_64.rpm
$rpm -ihv libtool-ltdl-2.2.6-15.5.el6.x86_64.rpm
```

### lcms-libs

``` bash
# lcms-libs
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/lcms-libs-1.19-1.el6.x86_64.rpm
$rpm -ihv lcms-libs-1.19-1.el6.x86_64.rpm

# lcms
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/lcms-1.19-1.el6.x86_64.rpm
$rpm -ihv lcms-1.19-1.el6.x86_64.rpm
```



``` bash
# ImageMagick
$ wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/ImageMagick-6.7.2.7-2.el6.x86_64.rpm
$ wget ftp://195.220.108.108/linux/centos/6.8/updates/x86_64/Packages/ImageMagick-6.7.2.7-5.el6_8.x86_64.rpm
```




## ImageMagick-devel

### bzip2-devel

``` bash
# bzip2
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/bzip2-1.0.5-7.el6_0.x86_64.rpm
$rpm -Uhv bzip2-1.0.5-7.el6_0.x86_64.rpm

# bzip2-libs
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/bzip2-libs-1.0.5-7.el6_0.x86_64.rpm
$rpm -Uhv bzip2-libs-1.0.5-7.el6_0.x86_64.rpm

# bzip2-devel
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/bzip2-devel-1.0.5-7.el6_0.x86_64.rpm
$rpm -ihv bzip2-devel-1.0.5-7.el6_0.x86_64.rpm
```

### freetype-devel

``` bash
# freetype
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/freetype-2.3.11-17.el6.x86_64.rpm
$rpm -Uhv freetype-2.3.11-15.el6_6.1.x86_64.rpm

# freetype-devel
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/freetype-devel-2.3.11-17.el6.x86_64.rpm
$rpm -ihv freetype-devel-2.3.11-15.el6_6.1.x86_64.rpm
```

### ghostscript-devel

``` bash
# ghostscript-devel
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/ghostscript-devel-8.70-21.el6.x86_64.rpm
$rpm -ihv ghostscript-devel-8.70-21.el6.x86_64.rpm
```

### jasper-devel

``` bash
# jasper-libs
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/jasper-libs-1.900.1-16.el6_6.3.x86_64.rpm
$rpm -Uhv jasper-libs-1.900.1-16.el6_6.3.x86_64.rpm

# libjpeg-turbo-devel
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libjpeg-turbo-devel-1.2.1-3.el6_5.x86_64.rpm
$rpm -ihv libjpeg-turbo-devel-1.2.1-3.el6_5.x86_64.rpm

# jasper-devel
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/jasper-devel-1.900.1-16.el6_6.3.x86_64.rpm
$rpm -ihv jasper-devel-1.900.1-16.el6_6.3.x86_64.rpm
```

### lcms-devel

``` bash
# lcms-devel
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/lcms-devel-1.19-1.el6.x86_64.rpm
$rpm -ihv lcms-devel-1.19-1.el6.x86_64.rpm
```

### libICE-devel

``` bash
# xorg-x11-proto-devel
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/xorg-x11-proto-devel-7.7-13.el6.noarch.rpm
$rpm -ihv xorg-x11-proto-devel-7.7-9.el6.noarch.rpm

# libICE-devel
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libICE-devel-1.0.6-1.el6.x86_64.rpm
$rpm -ihv libICE-devel-1.0.6-1.el6.x86_64.rpm
```

### libSM-devel

``` bash
# libSM
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libSM-1.2.1-2.el6.x86_64.rpm
$rpm -Uhv libSM-1.2.1-2.el6.x86_64.rpm

# libSM-devel
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libSM-devel-1.2.1-2.el6.x86_64.rpm
$rpm -ihv libSM-devel-1.2.1-2.el6.x86_64.rpm
```

### libX11-devel

``` bash
# libXau
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libXau-1.0.6-4.el6.x86_64.rpm
$rpm -Uhv libXau-1.0.6-4.el6.x86_64.rpm

# libXau-devel
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libXau-devel-1.0.6-4.el6.x86_64.rpm
$rpm -ihv libXau-devel-1.0.6-4.el6.x86_64.rpm

# libxcb-devel
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/libxcb-devel-1.11-2.el6.x86_64.rpm
$rpm -ihv libxcb-devel-1.9.1-3.el6.x86_64.rpm

# libX11-devel
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/libX11-devel-1.6.3-2.el6.x86_64.rpm
$rpm -ihv libX11-devel-1.6.0-6.el6.x86_64.rpm
```

### libXext-devel

``` bash
# libXext
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/libXext-1.3.3-1.el6.x86_64.rpm
$rpm -Uhv libXext-1.3.2-2.1.el6.x86_64.rpm

# libXext-devel
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libXext-devel-1.3.2-2.1.el6.x86_64.rpm
$rpm -ihv libXext-devel-1.3.2-2.1.el6.x86_64.rpm
```

### libXt-devel

``` bash
# libXt-devel
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/libXt-devel-1.1.4-6.1.el6.x86_64.rpm
$rpm -ihv libXt-devel-1.1.4-6.1.el6.x86_64.rpm
```

### libtiff-devel

``` bash
# libtiff
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libtiff-3.9.4-10.el6_5.x86_64.rpm
$rpm -Uhv libtiff-3.9.4-10.el6_5.x86_64.rpm

# libtiff-devel
$wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/libtiff-devel-3.9.4-10.el6_5.x86_64.rpm
$rpm -ihv libtiff-devel-3.9.4-10.el6_5.x86_64.rpm
```



``` bash
# ImageMagick-devel
$wget ftp://195.220.108.108/linux/centos/6.8/os/x86_64/Packages/ImageMagick-devel-6.7.2.7-2.el6.x86_64.rpm
$wget ftp://195.220.108.108/linux/centos/6.8/updates/x86_64/Packages/ImageMagick-devel-6.7.2.7-5.el6_8.x86_64.rpm
$rpm -ihv ImageMagick-devel-6.7.2.7-2.el6.x86_64.rpm
```



## 安装 bundler

*bundler-*.gem会事先提供*

``` bash
$ gem install bundler --local path/to/bundler-*.gem	
```





## Oracle

### 安装 Oracle

``` bash
# oracle-xe
$ rpm -ihv oracle-xe-11.2.0-1.0.x86_64.rpm

# 根据指示配置Oracle
$ /etc/init.d/oracle-xe configure
```

``` bash
# Oracle软件端口：8080
# Oracle Listener端口: 1521
# 密码：password
# 设置自动启动: y
```

``` bash
# 启动数据库
$ /etc/init.d/oracle-xe start

# 设置路径
# 加入以下到.bash_profile文件中
$ . /u01/app/oracle/product/11.2.0/xe/bin/oracle_env.sh
$ source ~/.bash_profile
```

### 创建用户
``` bash
$ sqlplus system/password
$ create user huanyu identified by huanyu;
$ grant CREATE SESSION, CREATE DATABASE LINK, CREATE TABLE, CREATE SEQUENCE, UNLIMITED TABLESPACE to huanyu;
```

### 安装开发者包
``` bash
$ rpm -ihv oracle-instantclient11.2-basic-11.2.0.4.0-1.x86_64.rpm
$ rpm -ihv oracle-instantclient11.2-devel-11.2.0.4.0-1.x86_64.rpm
```

### 配置iptables

``` bash
# 修改 /etc/sysconfig/iptables 文件
# 加入以下两条规则作为最先的两条规则
-A INPUT -m state --state NEW -p tcp --dport 1521 -j ACCEPT

# 保存退出之后，重启iptables
$ service iptables start

# 修改 /etc/sysconfig/ip6tables 文件
# 加入以下两条规则作为最先的两条规则
-A INPUT -m state --state NEW -p tcp --dport 1521 -j ACCEPT

# 保存退出之后，重启ip6tables
$ service ip6tables start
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
  adapter:  oracle_enhanced
  database: xe #这个是Oracle Listener名字，并不是实际的数据库名
  username: huanyu
  password: huanyu
  port:     1521
  host:     localhost # 如果要连接远程，切换为远程主机地址就好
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

##  数据库初始化
[数据库初始化步骤](https://github.com/Bill-SnowWolf/RHEL6-Offline-Deployment/wiki/%E6%95%B0%E6%8D%AE%E5%BA%93%E5%88%9D%E5%A7%8B%E5%8C%96)

## 启动
```
# 预编译资源
$ RAILS_ENV=production bundle exec rake assets:precompile

# 启动Unicorn主进程
$ RAILS_ENV=production bundle exec unicorn -D -c config/unicorn.rb

# 注：可能会得到.../pids/unicorn.rb unwritable。这个可能是因为那个文件夹还没有创建
```

到此，应用已经发布完成，可以使用了。