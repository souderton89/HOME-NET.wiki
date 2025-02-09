## Install: 
sudo dnf install epel-release -y
sudo dnf install gcc make iptables httpd nano -y

git clone https://github.com/opennds/opennds.git

cd opennds

make
sudo make install

