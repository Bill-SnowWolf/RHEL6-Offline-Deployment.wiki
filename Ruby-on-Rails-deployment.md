# Development Tools
## Install autoconf 

```
# m4
$ wget ftp://rpmfind.net/linux/sourceforge/f/fu/fuduntu-el/el6/current/UNSTABLE/SRPMS/m4-1.4.14-1.el6.src.rpm

# autoconf
$ wget ftp://rpmfind.net/linux/sourceforge/s/sr/sroycoderhelrpm/SRPMS/autoconf-2.68-4.el6.sroycode.src.rpm
```

# Install GCC

Reference: https://gcc.gnu.org/install/index.html

### cloog-ppl

```
# ppl
$ wget ftp://rpmfind.net/linux/centos/6.7/os/x86_64/Packages/ppl-0.10.2-11.el6.x86_64.rpm

# cloog-ppl
$ wget ftp://rpmfind.net/linux/centos/6.7/os/x86_64/Packages/cloog-ppl-0.15.7-1.2.el6.x86_64.rpm
```
### cpp

```
# mpfr
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/mpfr-2.4.1-6.el6.x86_64.rpm

# cpp
$ wget ftp://rpmfind.net/linux/centos/6.7/os/x86_64/Packages/cpp-4.4.7-16.el6.x86_64.rpm
```

### glibc-devel

```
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

### libgomp

```
# Upgrade libgomp
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libgomp-4.4.7-16.el6.x86_64.rpm
$ rpm -U -ihv libgomp-4.4.7-16.el6.x86_64.rpm
```

### libgcc
```
# Upgrade libgcc
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/libgcc-4.4.7-16.el6.x86_64.rpm
$ rpm -U -ihv libgcc-4.4.7-16.el6.x86_64.rpm
```

### gcc

```
# gcc
$ wget http://centos.bhs.mirrors.ovh.net/ftp.centos.org/6.7/os/x86_64/Packages/gcc-4.4.7-16.el6.x86_64.rpm
```




References

http://www.cyberciti.biz/faq/centos-rhel-7-redhat-linux-install-gcc-compiler-development-tools/

http://unix.stackexchange.com/questions/89305/how-to-install-gcc-without-internet-connection

http://stackoverflow.com/questions/9427553/how-to-download-a-file-from-server-using-ssh

https://wiki.postgresql.org/wiki/PostgreSQL_on_RedHat_Linux



