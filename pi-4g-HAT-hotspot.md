https://www.raspberrypi.org/forums/viewtopic.php?p=1374909#p1450784

forwarding/bridging data from one interface to another:
https://snikt.net/blog/2019/06/22/building-an-lte-access-point-with-a-raspberry-pi/

==============================================================
`passwd`
`sudo apt update`
`sudo apt upgrade`
`sudo apt install hostapd dnsmasq libqmi-utils udhcpc`

`sudo echo 'denyinterfaces wlan0' >> /etc/dhcpcd.conf`

`sudo nano /etc/network/interfaces    #add this at the end:`
    `auto lo
    iface lo inet loopback

    auto wwan0
    iface wwan0 inet dhcp

    allow-hotplug wlan0
    iface wlan0 inet static
        address 192.168.5.1
        netmask 255.255.255.0
        network 192.168.5.0
        broadcast 192.168.5.255`

`sudo rfkill list`
`sudo rfkill unblock wlan`
`sudo rfkill list`

`sudo nano /etc/hostapd/hostapd.conf    #write this:`
    `interface=wlan0
    driver=nl80211
    ssid=NETWORK
    hw_mode=g
    channel=6
    ieee80211n=1
    wmm_enabled=1
    ht_capab=[HT40][SHORT-GI-20][DSSS_CCK-40]
    macaddr_acl=0
    auth_algs=1
    ignore_broadcast_ssid=0
    wpa=2
    wpa_key_mgmt=WPA-PSK
    wpa_passphrase=abetterpasswordthanthis
    rsn_pairwise=CCMP`

`sudo echo 'DAEMON_CONF="/etc/hostapd/hostapd.conf"' >> /etc/default/hostapd`

`sudo systemctl status hostapd` \n
`sudo systemctl unmask hostapd` \n
`sudo systemctl status hostapd` \n
`sudo systemctl start hostapd` \n

`sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.bak`
`sudo nano /etc/dnsmasq.conf    #write this:`
    `interface=wlan0 
    listen-address=192.168.5.1
    bind-interfaces 
    server=8.8.8.8
    domain-needed
    bogus-priv
    dhcp-range=192.168.5.100,192.168.5.200,24h`

`sudo reboot`

`sudo echo 'net.ipv4.ip_forward=1' >> /etc/sysctl.conf`

`sudo ifconfig `

`sudo iptables -A FORWARD -i wwan0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT`
`sudo iptables -A FORWARD -i wlan0 -o wwan0 -j ACCEPT`
`sudo iptables -t nat -A POSTROUTING -o wwan0 -j MASQUERADE`

`sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"`
`sudo nano /etc/rc.local`
`sudo reboot`

`sudo iptables -L -v`
`sudo iptables -L -v -t nat`

#set wwan0 to raw-ip:
`sudo ip link set dev wwan0 down`
`sudo echo 'Y' | sudo tee /sys/class/net/wwan0/qmi/raw_ip`
`sudo ip link set dev wwan0 up`
`cat /sys/class/net/wwan0/qmi/raw_ip`

#prepare qmi
`sudo qmicli -d /dev/cdc-wdm0 --dms-get-operating-mode`
`sudo qmicli -d /dev/cdc-wdm0 --dms-set-operating-mode='online'`
`sudo qmicli -d /dev/cdc-wdm0 --dms-get-operating-mode`

`sudo qmicli -d /dev/cdc-wdm0 --nas-get-signal-strength`
`sudo qmicli -d /dev/cdc-wdm0 --nas-get-home-network`

#connect to Vodafone
`sudo qmicli -d /dev/cdc-wdm0 --device-open-net="net-raw-ip|net-no-qos-header" --wds-start-network="apn='pp.vodafone.co.uk',ip-type=4" --client-no-release-cid`
`sudo udhcpc -i wwan0`

`ping 1.1.1.1`
`sudo ifconfig `


