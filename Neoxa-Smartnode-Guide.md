
## 1: Switch to root user, update your server and install Unzip and fail2ban. 
```
sudo su
```

```
apt update && sudo apt upgrade -y && sudo apt install -y unzip fail2ban
```

## 2: Add a swap file

See if there's already a swap file:
```
swapon --show
```
If there's no output, it means there is no active swap file.
Let's create a swap file:
```
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

## 3: Secure server: Enable UFW, open ports
```
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 8788/tcp
sudo ufw enable
```
## 4: Secure server: Enable UFW, open ports
Open the fail2ban configuration file
```
sudo nano /etc/fail2ban/jail.local
```
Copy and paste the following:
```
[sshd]
enabled = true
port = 22
logpath = /var/log/auth.log
maxretry = 3
```
With these settings, Fail2Ban will be active for SSH, monitoring the specified log file for failed login attempts, and after three unsuccessful attempts from the same IP address, it will take appropriate action to block that IP. Next, you will reboot your server:
```
reboot
```

## 5: Add a system user, create a Neoxa Directory and download the latest daemon
Create a system user:
```
sudo adduser new_username
```
Download and unzip the latest Neoxa daemon:
```
wget https://github.com/NeoxaChain/Neoxa/releases/download/v5.1.1.3/neoxad-5.1.1.3-linux64.zip
```
```
unzip neoxad-5.1.1.3-linux64.zip
```
```
mkdir ~/.neoxacore && touch ~/.neoxacore/neoxa.conf
```
```
echo "daemon=1" >> ~/.neoxacore/neoxa.conf
```


