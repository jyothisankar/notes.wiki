### Using ip commands

chzdev -e 1b40
ip link add link enc1b40 name vlan1b40 type vlan id 430

ip addr add 10.43.0.55/24 dev vlan1b40

ip route add default via 10.43.0.1 dev vlan1b40

ip link set dev vlan1b40 up

sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

iptables -D INPUT -p tcp -m tcp --dport 443 -j ACCEPT

### Using nmcli commands

chzdev -e 1b40

nmcli connection add type ethernet ifname enc con-name MyConnection

nmcli connection modify enc1000 ipv4.method auto

nmcli connection up MyConnection


nmcli connection add type vlan ifname enc1000.430 dev enc id 430 con-name MyVLANConnection

nmcli connection modify MyVLANConnection ipv4.address 10.43.0.75/24 ipv4.gateway 10.43.0.1 ipv4.method manual

nmcli connection up MyVLANConnection