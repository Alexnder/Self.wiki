`#!/bin/sh`

`INET_IFACE1=eth0`

`start_fw()`
`{`
	`echo 1> /proc/sys/net/ipv4/ip_forward`
	`iptables -F`
	`iptables -X`
	`iptables -P INPUT DROP`
	`iptables -P FORWARD DROP`
	`iptables -P OUTPUT DROP`
	`iptables -A INPUT -i lo -j ACCEPT`
	`iptables -A OUTPUT -o lo -j ACCEPT`
	`iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT`
	`iptables -A OUTPUT -m state --state ESTABLISHED,RELATED -j ACCEPT`
	`iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT`
	
	`#http для отдела продаж`
	`iptables -A FORWARD -p tcp -m tcp --dport 80 --sport 80 -d 192.168.1.1/4 -j ACCEPT`
	`iptables -A FORWARD -p udp -m udp --dport 80 --sport 80 -d 192.168.1.1/4 -j ACCEPT`
	`iptables -A FORWARD -p tcp -m tcp --dport 80 --sport 80 -s 192.168.1.1/4 -j ACCEPT`
	`iptables -A FORWARD -p udp -m udp --dport 80 --sport 80 -s 192.168.1.1/4 -j ACCEPT`
	
	`#ssl для бухгалтерии`
	`iptables -A FORWARD -p tcp -m tcp --dport 443 --sport 443 -d 192.168.1.5/3 -j ACCEPT`
	`iptables -A FORWARD -p tcp -m tcp --dport 443 --sport 443 -s 192.168.1.5/3 -j ACCEPT`
	
	`#ftp для разработчиков`
	`iptables -A FORWARD -p tcp -m tcp --dport 21 --sport 21 -d 192.168.1.9/5 -j ACCEPT`
	`iptables -A FORWARD -p tcp -m tcp --dport 21 --sport 21 -s 192.168.1.9/5 -j ACCEPT`
	
	`#DNS`
	`iptables -A FORWARD -p tcp -m tcp --dport 53 --sport 53 -j ACCEPT`
	`iptables -A FORWARD -p tcp -m tcp --dport 53 --sport 53 -j ACCEPT`
	
	`#https на почтовый сервер из внешней сети`
	`iptables -A FORWARD -p tcp -i $INET_IFACE1 -m tcp --dport 443 --sport 443 -d 192.168.1.21 -j ACCEPT`
	`iptables -A FORWARD -p tcp -i $INET_IFACE1 -m tcp --dport 443 --sport 443 -s 192.168.1.21 -j ACCEPT`
	
	`#ICQ заблокирован`
	`iptables -A FORWARD -p tcp -m tcp --dport 5190 --sport 5190 -j DROP`
	`iptables -A FORWARD -p tcp -m tcp --dport 5190 --sport 5190 -j DROP`
	
	`#внешние smtp сервера заблокированы`
	`iptables -A FORWARD -p tcp -i $INET_IFACE1 -m tcp --dport 25 --sport 25 -j DROP`
	`iptables -A FORWARD -p udp -i $INET_IFACE1 -m udp --dport 25 --sport 25 -j DROP`
	
	`#доступ к бухгалтерам у гендиректора`
	`iptables -A FORWARD -p tcp -d 192.168.1.5/3 -s 192.168.1.15 -j ACCEPT`
	`iptables -A FORWARD -p udp -d 192.168.1.5/3 -s 192.168.1.15 -j ACCEPT`
	
	`#www.darpa.mil`
	`iptables -A FORWARD -p tcp -m tcp --dport 80 --sport 80 -d 208.73.211.230 -j DROP`
	
	`#www.livejournal.com`
	`iptables -A FORWARD -p tcp -m tcp --dport 80 --sport 80 -d 208.93.0.128 -j DROP`
	
	`iptables -L -v -x`
`}`

`case "" in `
`start) echo -n "Starting firewall"`
	`start_fw`
	`echo "."`
	`;;		`
`stop) echo -n "Stopping firewall"`
	`iptables -F`
	`iptables -X`
	`echo "."`
	`;;`
`esac`
`exit 0`

