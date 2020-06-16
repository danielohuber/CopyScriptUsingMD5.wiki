Welcome to the CopyScriptUsingMD5 wiki!

use script on raspberry pi(4) raspbian, 

From : 
to extract (copy) usb drives / external hdd's 

To : 
webdav cloud service. (stack)

How to setup : (using version : 
on Raspbian : 

sudo apt-get update
sudo apt-get -y install davfs2
 > prompt : set YES for all users.
sudo usermod -aG davfs2 pi
sudo mkdir -m 700 /home/pi/STACK
sudo chown pi:pi /home/pi/STACK

command : 
pi@raspberrypi:~ $ echo "https://something.stackstorage.com/remote.php/webdav /home/pi/STACK davfs rw,user,uid=pi,auto,_netdev 0 0" | sudo tee -a /etc/fstab

# adjusted with auto,_netdev

sudo mkdir -m 755 /home/pi/.davfs2
sudo cp /etc/davfs2/secrets /home/pi/.davfs2
sudo chown -R pi:pi /home/pi/.davfs2

echo "https://<stack-naam>.stackstorage.com/remote.php/webdav <stack-gebruiker> <stack-wachtwoord>" | sudo tee -a /home/<linux-gebruiker>/.davfs2/secrets

echo "mount ~/STACK" | sudo tee -a /home/pi/.profile