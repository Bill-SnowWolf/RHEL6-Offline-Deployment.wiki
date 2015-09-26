## Install Git (Not Finished)

http://pkgs.repoforge.org/git/git-1.7.12.4-1.el6.rfx.x86_64.rpm



#### Install Git Dependencies

``` bash
# perl-libs 4:5.10.1-141.el6
$ wget ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/perl-libs-5.10.1-141.el6.x86_64.rpm
$ wget
ftp://195.220.108.108/linux/centos/6.7/os/x86_64/Packages/perl-libs-5.10.1-141.el6.i686.rpm

# perl(Git)
$ wget ftp://rpmfind.net/linux/centos/6.7/os/x86_64/Packages/perl-5.10.1-141.el6.x86_64.rpm



# Download git rpm package
$ wget http://pkgs.repoforge.org/git/git-1.7.10.4-1.el6.rfx.x86_64.rpm

# Download dependencies: 
# perl-Git, perl(Git)
$ wget ftp://rpmfind.net/linux/dag/redhat/el6/en/i386/extras/RPMS/perl-Git-1.7.12.4-1.el6.rfx.i686.rpm

```



# Development Tools

## Install autoconf

``` bash
# automake
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/automake-1.11.1-4.el6.noarch.rpm
$ rpm -ihv automake-1.11.1-4.el6.noarch.rpm
```



## Install automake

``` bash
# m4
$ wget ftp://rpmfind.net/linux/sourceforge/f/fu/fuduntu-el/el6/current/UNSTABLE/SRPMS/m4-1.4.14-1.el6.src.rpm

# autoconf
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/autoconf-2.63-5.1.el6.noarch.rpm
```





## Install GCC

Reference: https://gcc.gnu.org/install/index.html

#### cloog-ppl

``` bash
# ppl
$ wget ftp://rpmfind.net/linux/centos/6.7/os/x86_64/Packages/ppl-0.10.2-11.el6.x86_64.rpm

# cloog-ppl
$ wget ftp://rpmfind.net/linux/centos/6.7/os/x86_64/Packages/cloog-ppl-0.15.7-1.2.el6.x86_64.rpm
```



#### cpp

``` bash
# mpfr
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/mpfr-2.4.1-6.el6.x86_64.rpm

# cpp
$ wget ftp://rpmfind.net/linux/centos/6.7/os/x86_64/Packages/cpp-4.4.7-16.el6.x86_64.rpm
```



#### glibc-devel

``` bash
# kernel-headers
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/kernel-headers-2.6.32-573.7.1.el6.x86_64.rpm

# Upgrade glibc-common
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/glibc-common-2.12-1.166.el6_7.3.x86_64.rpm
# may be glibc-common is installed already
# try to use $ rpm -U -ihv *.rpm to upgrade(overwrite)

# Upgrade glibc
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/glibc-2.12-1.166.el6_7.3.x86_64.rpm

# glibc-headers
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/glibc-headers-2.12-1.166.el6_7.3.x86_64.rpm

# glibc-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/glibc-devel-2.12-1.166.el6_7.3.x86_64.rpm
```

#### libgomp

``` bash
# Upgrade libgomp
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libgomp-4.4.7-16.el6.x86_64.rpm
$ rpm -U -ihv libgomp-4.4.7-16.el6.x86_64.rpm
```

#### libgcc

``` bash
# Upgrade libgcc
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libgcc-4.4.7-16.el6.x86_64.rpm
$ rpm -U -ihv libgcc-4.4.7-16.el6.x86_64.rpm
```

#### gcc

``` bash
# gcc
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/gcc-4.4.7-16.el6.x86_64.rpm
```





``` bash
# Download Gcc source
$ wget http://gcc.parentingamerica.com/releases/gcc-4.9.3/gcc-4.9.3.tar.bz2
$ wget http://gcc.parentingamerica.com/releases/gcc-4.4.7/gcc-4.4.7.tar.bz2
$ MKDIR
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
```



## NodeJS

``` bash
# Install NodeJS
$ wget https://rpm.nodesource.com/pub/el/6/x86_64/nodejs-0.10.40-1nodesource.el6.x86_64.rpm
```







# Install Ruby 2.2.2 from rvm:

## Install RVM

``` bash
# Download rvm tar ball
$ curl -kSL https://github.com/rvm/rvm/tarball/stable -o rvm-stable.tar.gz

# Unpack
$ mkdir rvm
$ cd rvm
$ tar --strip-components=1 -xzf ../rvm-stable.tar.gz

# Install
$ ./install --auto-dotfiles
```



## Install Ruby 2.2.2 from source

### Download Ruby, ruby gems and yaml



### Install dependencies for Ruby

``` bash
# Disable automatic dependencies fetching
$ rvm autolibs read-fail

# Query dependencies
$ rvm requirements
```



#### openssl-devel

``` bash
## krb5 dependencies
# keyutils-libs
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/keyutils-libs-1.4-5.el6.x86_64.rpm
$ rpm -U -ihv keyutils-libs-1.4-5.el6.x86_64.rpm

# keyutils-libs-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/keyutils-libs-devel-1.4-5.el6.x86_64.rpm

# Update krb5-workstation & krb5-libs
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/krb5-workstation-1.10.3-42.el6.x86_64.rpm
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/krb5-libs-1.10.3-42.el6.x86_64.rpm
$ rpm -U -ihv krb5-workstation-1.10.3-42.el6.x86_64.rpm krb5-libs-1.10.3-42.el6.x86_64.rpm

# libcom_err
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libcom_err-1.41.12-22.el6.x86_64.rpm
$ rpm -U -ihv libcom_err-1.41.12-22.el6.x86_64.rpm

# libcom_err-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libcom_err-devel-1.41.12-22.el6.x86_64.rpm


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

# openssl-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/openssl-devel-1.0.1e-42.el6.x86_64.rpm
$ rpm -ihv openssl-devel-1.0.1e-42.el6.x86_64.rpm
```

#### libyaml-devel

``` bash
# libyaml
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libyaml-0.1.3-4.el6_6.x86_64.rpm

# libyaml-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libyaml-devel-0.1.3-4.el6_6.x86_64.rpm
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

#### Install dependencies - libxml2-devel

``` bash
# libxml2-python & libxml2
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libxml2-python-2.7.6-20.el6.x86_64.rpm
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libxml2-2.7.6-20.el6.x86_64.rpm

# Need to install at the same time
$ rpm -U -ihv libxml2-python-2.7.6-20.el6.x86_64.rpm libxml2-2.7.6-20.el6.x86_64.rpm

# libxml2-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libxml2-devel-2.7.6-20.el6.x86_64.rpm
```

#### Install dependencies - libxslt-devel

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

# Install libxslt
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libxslt-1.1.26-2.el6_3.1.x86_64.rpm

# Install libxslt-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libxslt-devel-1.1.26-2.el6_3.1.x86_64.rpm
```



## Install Ruby 2.2.2 from rvm

``` bash
# clean
# Note: /usr/local/rvm is the installation path, this may vary for different system, please check in advance
$ echo "" > /usr/local/rvm/gemsets/default.gems
$ echo "" > /usr/local/rvm/gemsets/global.gems

# Install Ruby 2.2.2
$ rvm install 2.2.2 --rubygems 2.4.6
```







## Install Ruby 2.2.3 from source

``` bash
# Install Ruby 2.2.3:

Install Ruby from Source:

​``` bash
## Update & Install dependencies
# Update zlib
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/zlib-1.2.3-29.el6.x86_64.rpm
$ rpm -U -ihv zlib-1.2.3-29.el6.x86_64.rpm

# Install zlib-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/zlib-devel-1.2.3-29.el6.x86_64.rpm

## Install Ruby from source
$ wget https://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.3.tar.gz
$ tar -xf ruby-2.2.3.tar.gz
$ cd ruby-2.2.3.tar.gz
$ ./configure
$ make
$ sudo make install
```



### Install Ruby development libraries

``` bash
# ruby rpm?
$ wget ftp://195.220.108.108/linux/fedora/linux/updates/22/x86_64/r/ruby-2.2.3-44.fc22.x86_64.rpm

# ruby-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/ruby-devel-1.8.7.374-4.el6_6.x86_64.rpm
$ wget ftp://195.220.108.108/linux/fedora/linux/updates/22/x86_64/r/ruby-devel-2.2.3-44.fc22.x86_64.rpm
```





## Install bundler

*Do this in another machine*

Download the source:

``` bash
$ git clone https://github.com/bundler/bundler.git
```

Compile the gem:

``` bash
# Inside repo
$ rake build
$ cd pkg
# Your gem file will be there
```

*Do this in RHEL*

Build gem from local source

``` bash
$ gem install bundler --local path/to/bundler-*.gem	
```





## PostgreSQL

### Install PostgreSQL

``` bash
# Update openssl
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/openssl-1.0.1e-42.el6.x86_64.rpm
$ rpm -U -ihv openssl-1.0.1e-42.el6.x86_64.rpm

# postgresql-libs
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/postgresql-libs-8.4.20-3.el6_6.x86_64.rpm

# postgresql
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/postgresql-8.4.20-3.el6_6.x86_64.rpm

# postgresql-devel
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/postgresql-devel-8.4.20-3.el6_6.x86_64.rpm

# postgresql-server
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/updates/x86_64/Packages/postgresql-server-8.4.20-3.el6_6.x86_64.rpm
```

### Configure PostgreSQL

``` bash
# Initialize database
$ service postgresql initdb

# Start postgresql
$ service postgresql start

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
```



## Install libraries required by rmagick

``` bash
libjpeg-turbo-devel
	libjpeg-turbo
libpng-devel
	libpng
glib2-devel
	glib2
fontconfig-devel
	freetype-devel
    	freetype
    fontconfig
zlib-devel # May not needed
gtk2-immodule-xim
	gtk2
libwmf-devel
	atk-devel
    cairo-devel
    gdk -pixbuf2-devel
    gl -manpages
    gtk2-devel
    harfbuzz-devel
    libX11-devel
    libXau-devel
    libXcomposite-devel
    ...

```

# Import Sourcecode

``` bash
# Copy sourcecode to a folder
# assume folder path is ~/www/huanyu
```



## Bundle Install

``` bash
$ bundle install --local
```







## Get Source

``` 
git clone https://github.com/Bill-SnowWolf/mm-test.git
```





Install Pg:

``` bash
$ yum install postgresql-libs
$ yum install postgresql-devel # Needed
```





Install Rmagick:

``` bash
$ sudo yum install libjpeg-devel libpng-devel glib2-devel fontconfig-devel zlib-devel libwmf-devel freetype-devel libtiff-devel
$ wget ftp://ftp.imagemagick.org/pub/ImageMagick/ImageMagick-6.3.2-9.tar.gz
$ tar zxzvf ImageMagick-6.3.2-9.tar.gz # cd ImageMagick-6.3.2-9
$ ./configure
$ make
$ sudo make install

$ yum install ImageMagick-devel

$ sudo gem install rmagick
```

install development tools





Required for `yum install ImageMagick-devel`

``` 
ImageMagick-devel
ImageMagick
OpenEXR-libs
bzip2-devel
ghostscript-devel
jlmbase
jasper-devel
lcms-devel
libICE-devel
libSM-devel
libXt-devel

```



Required for `Ruby 2.2.2` from `rvm`

``` 
patch
libyaml-devel
glibc-headers
autoconf
gcc-c++
glibc-devel
patch
readline-devel
zlib-devel
libffi-devel
openssl-devel
automake
libtool
bison
sqlite-devel

```

`https://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.3.tar.gz`





## References

- http://www.cyberciti.biz/faq/centos-rhel-7-redhat-linux-install-gcc-compiler-development-tools/
  
- http://unix.stackexchange.com/questions/89305/how-to-install-gcc-without-internet-connection
  
- http://stackoverflow.com/questions/9427553/how-to-download-a-file-from-server-using-ssh
  
- https://wiki.postgresql.org/wiki/PostgreSQL_on_RedHat_Linux
  
  ​
  
  ​
  
  ​
