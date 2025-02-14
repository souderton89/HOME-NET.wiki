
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


# Network Interface Configurations
HS_WANIF="eth0"      # WAN interface (connected to the internet)
HS_LANIF="eth1"      # LAN interface (Captive Portal Network)

# DHCP Forwarding
HS_DHCPSERVER="10.100.0.6"   # Forwarding DHCP requests to your DHCP server
HS_DNS1="10.100.0.6"         # Your DNS server
HS_DNS2="10.100.0.10"        # Secondary DNS (optional)

# Captive Portal Configuration
HS_UAMLISTEN="10.1.0.1"       # CoovaChilli gateway IP
HS_UAMPORT="3990"
HS_UAMFORMAT="https://your-captive-portal/login.php"
HS_UAMHOMEPAGE="https://your-captive-portal/home.php"
HS_UAMSECRET="uam_secret"
HS_NASID="coovachilli"

# RADIUS Authentication (Using FreeRADIUS with LDAP)
HS_RADIUS="127.0.0.1"
HS_RADIUS2="127.0.0.1"
HS_RADSECRET="radius_secret"

# Enable LDAP Authentication
HS_LDAPENABLE=on
HS_LDAPSERVER="ldap://your-ldap-server"
HS_LDAPDN="cn=admin,dc=yourdomain,dc=com"
HS_LDAPPASSWORD="your-ldap-password"
HS_LDAPFILTER="(&(uid=%u)(objectclass=person))"

# UAM Allowed Websites (Pre-login Allowed Sites)
HS_UAMALLOW="yourwebsite.com, google.com"

# Allow DNS Requests Before Authentication
HS_UAMANYDNS=on

# Logging (Optional)
HS_SSID="CoovaHotspot"










































































































