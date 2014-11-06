Welcome to the openwrt wiki!
安装
opkg update

开启sftp
opkg install openssh-sftp-server

sftp 上传 ss 客户端，然后本地安装
opkg install /root/shadowsocks-libev-polarssl_1.4.8-1_ar71xx.ipk

开机启动 ss
/etc/init.d/shadowsocks enable

配置 ss

# cat /etc/ss-redir.json 
{
        "server": "server.com",
        "server_port": 1234,
        "local_port": 1081,
        "password": "password",
        "method": "rc4-md5"
}


配置ss 透明代理
# cat /etc/ss-redir.json 
{
        "server": "server.com",
        "server_port": 7911,
        "local_port": 1081,
        "password": "password",
        "method": "rc4-md5"
}

修改默认 ss 启动脚本
root@ViVAWrt:/etc/config# cat /etc/init.d/shadowsocks 
#!/bin/sh /etc/rc.common

START=95

SERVICE_USE_PID=1
SERVICE_WRITE_PID=1
SERVICE_DAEMONIZE=1

CONFIG=/etc/shadowsocks.json

start() {
        # Client Mode
        service_start /usr/bin/ss-local -c $CONFIG
        service_start /usr/bin/ss-redir -c /etc/ss-redir.json

        # Proxy Mode
        #service_start /usr/bin/ss-redir -c $CONFIG
}

stop() {
        # Client Mode
        service_stop /usr/bin/ss-local
        service_stop /usr/bin/ss-redir

        # Proxy Mode
        #service_stop /usr/bin/ss-redir
}


安装ipset 
opkg update
opkg install kmod-ipt-ipset ipset ipset-dns

替换默认的 dnsmasq
opkg remove dnsmasq
opkg install dnsmasq-full



设置 firewall
cat /etc/firewall.user
ipset -N setmefree iphash
iptables -t nat -A PREROUTING -p tcp -m set --match-set setmefree dst -j REDIRECT --to-port 1081



设置 dnsmasq / ipset, dns 污染直接使用 opendns 的 dnscrypt
# cat /etc/dnsmasq.d/ipset.shadowsocks.org 
server=/.shadowsocks.org/208.67.220.220#443
ipset=/.shadowsocks.org/setmefree

server=/www.whatismyip.com/
ipset=/www.whatismyip.com/setmefree

server=/www.whereisip.net/208.67.222.222#443
ipset=/www.whereisip.net/setmefree

#Google and Youtube
server=/.google.com/208.67.222.222#443
server=/.google.com.hk/208.67.222.222#443
server=/.gstatic.com/208.67.222.222#443
server=/.ggpht.com/208.67.222.222#443
server=/.googleusercontent.com/208.67.222.222#443
server=/.appspot.com/208.67.222.222#443
server=/.googlecode.com/208.67.222.222#443
server=/.googleapis.com/208.67.222.222#443
server=/.gmail.com/208.67.222.222#443
server=/.google-analytics.com/208.67.222.222#443
server=/.youtube.com/208.67.222.222#443
server=/.googlevideo.com/208.67.222.222#443
server=/.youtube-nocookie.com/208.67.222.222#443
server=/.ytimg.com/208.67.222.222#443
server=/.blogspot.com/208.67.222.222#443
server=/.blogger.com/208.67.222.222#443
ipset=/.google.com/setmefree
ipset=/.google.com.hk/setmefree
ipset=/.gstatic.com/setmefree
ipset=/.ggpht.com/setmefree
ipset=/.googleusercontent.com/setmefree
ipset=/.appspot.com/setmefree
ipset=/.googlecode.com/setmefree
ipset=/.googleapis.com/setmefree
ipset=/.gmail.com/setmefree
ipset=/.google-analytics.com/setmefree
ipset=/.youtube.com/setmefree
ipset=/.googlevideo.com/setmefree
ipset=/.youtube-nocookie.com/setmefree
ipset=/.ytimg.com/setmefree
ipset=/.blogspot.com/setmefree
ipset=/.blogger.com/setmefree


#FaceBook
server=/.facebook.com/208.67.222.222#443
server=/.thefacebook.com/208.67.222.222#443
server=/.facebook.net/208.67.222.222#443
server=/.fbcdn.net/208.67.222.222#443
server=/.akamaihd.net/208.67.222.222#443
ipset=/.facebook.com/setmefree
ipset=/.thefacebook.com/setmefree
ipset=/.facebook.net/setmefree
ipset=/.fbcdn.net/setmefree
ipset=/.akamaihd.net/setmefree

#Twitter
server=/.twitter.com/208.67.222.222#443
server=/.t.co/208.67.222.222#443
server=/.bitly.com/208.67.222.222#443
server=/.twimg.com/208.67.222.222#443
server=/.tinypic.com/208.67.222.222#443
server=/.yfrog.com/208.67.222.222#443
ipset=/.twitter.com/setmefree
ipset=/.t.co/setmefree
ipset=/.bitly.com/setmefree
ipset=/.twimg.com/setmefree
ipset=/.tinypic.com/setmefree
ipset=/.yfrog.com/setmefree

/etc/init.d/dnsmasq restart
/etc/init.d/firewall restart

参考资料
http://blog.berry10086.com/Tech/Openwrt/openwrt-shadowsocks-ipset/

http://hong.im/2014/03/16/configure-an-openwrt-based-router-to-use-shadowsocks-and-redirect-foreign-traffic/



动态DDNS


config service "systemns"
    option enabled "1"
    option interface "wan"

    option service_name "system-ns.com"
    option DOMAIN "viva.system-ns.net"
    option PASSWORD "29317951d9139d957887451543c19a3f"

    option ip_source "network"
    option ip_network "wan"

    option force_interval "24"
    option force_unit "hours"
    option check_interval "5"
    option check_unit "minutes"

    option update_url "http://system-ns.com/api?type=dynamic&domain=[DOMAIN]&command=set&token=[PASSWORD]&ip=[IP]"


config service "changeip"                                     
    option enabled "1"                                         
    option interface "wan"
 
    option service_name "changeip.com"                                 
    option DOMAIN "viva.dhcp.biz"                              
    option PASSWORD "vvvvvv"              
    option USERNAME "unstable@gmail.com"
 
    option ip_source "network"                                     
    option ip_network "wan"                                       
                                                                 
    option force_interval "24"         
    option force_unit "hours"
    option check_interval "5"                                   
    option check_unit "minutes"                                 
    option update_url "http://[USERNAME]:[PASSWORD]@nic.changeip.com/nic/update?u=[USERNAME]&p=[PASSWORD]&cmd=update&hostname=[DOMAIN]&ip=[IP]" 

debug ddns
/usr/lib/ddns/dynamic_dns_updater.sh changeip
/usr/lib/ddns/dynamic_dns_updater.sh systemns
