## Install SSH Server
```sh
sudo apt install openssh-server
```
### Activate the SSH Server
```sh
sudo systemctl start ssh
```
### Enable the SSH service
```sh
sudo systemctl enable ssh
```
### Check the status of the SSH service
```sh
sudo systemctl status ssh
```
### Add the Firewall Rules
```sh
sudo apt install ufw
```
### If the Port is Default (22)
```sh
sudo ufw allow ssh
```
### If the Port is Other Than Default
```sh
sudo ufw allow <port-no>
```
### Check the status of the ufw utility
```sh
sudo ufw status verbose
```
### Test the SSH Server on Debian 12
```sh
ssh <username> @<Server-IPAddress>
```
## Instalacion de Htop
```sh
sudo apt-get install htop
```

