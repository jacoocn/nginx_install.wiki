#!/bin/bash
PATH=/bin:/sbin:/usr/bin:/usr/sbin:/usr/local/bin:/usr/local/sbin:~/bin
export PATH
 
# Check if user is root
if [ $(id -u) != "0" ]; then
    echo "Error: You must be root to run this script, please use root to install this shell script"
    exit 1
fi
 
groupadd nginx
useradd -s /sbin/nologin -g nginx nginx 

rpm -ivh http://nginx.org/packages/centos/6/noarch/RPMS/nginx-release-centos-6-0.el6.ngx.noarch.rpm

yum -y install gcc gcc-c++ autoconf automake re pcre-devel zlib zlib-devel openssl openssl-devel

yum install nginx -y

 
chkconfig --level 345 nginx on
 
service nginx start
 
ps aux |grep nginx