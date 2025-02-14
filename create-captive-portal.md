
![image](https://github.com/user-attachments/assets/da0a7097-c1a6-43ab-aa99-4fd6db069957)

sudo dnf install -y epel-release
sudo dnf install -y gcc make automake libtool pkgconfig libnl3-devel json-c-devel libcurl-devel freeradius freeradius-utils freeradius-ldap httpd php php-fpm


cd /usr/local/src/
sudo git clone https://github.com/coova/coova-chilli.git
cd coova-chilli
sudo ./bootstrap
sudo ./configure --prefix=/usr --sysconfdir=/etc --localstatedir=/var --enable-scripts --enable-largelimit
sudo make
sudo make install


![image](https://github.com/user-attachments/assets/da0a7097-c1a6-43ab-aa99-4fd6db069957)
sudo nano /etc/chilli/defaults
