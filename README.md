# vanhanh
#ping bị lỗi ping: google.com: Temporary failure in name resolution
<img width="472" height="24" alt="image" src="https://github.com/user-attachments/assets/f90b0797-7883-489d-be85-be62f74673a1" />
echo -e "nameserver 8.8.8.8\nnameserver 1.1.1.1" | sudo tee /etc/resolv.conf > /dev/null
sudo nano /etc/sysctl.conf
#tat IPv6
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
sysctl -p
