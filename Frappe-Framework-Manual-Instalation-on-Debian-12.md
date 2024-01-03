# Frappe Framework Manual Instalation

Instalación manual de frappe framework paso a paso en un sistema Debian 12

### Permisos de sudo al usuario local si no se han asignado 
```sh
$ su - root

# usermod -aG sudo NombreDelUsuario
# reboot
```
### Actualizar apt

```sh
sudo apt update
```

### Instalar complementos necesarios para el framework

```sh
sudo apt install python3-dev python3-venv yarnpkg nginx supervisor fail2ban libffi-dev git python3-pip python3-testresources libssl-dev gcc g++ make python3.11 python3.11-full python3-setuptools python3.11-venv

```
### Confirmar la instalación de software-properties-common
```sh
sudo apt-get update
sudo apt-get install software-properties-common
```
### Instalar y configurar mariadb
```sh
sudo apt install mariadb-server
sudo mysql_secure_installation


  In order to log into MariaDB to secure it, we'll need the current
  password for the root user. If you've just installed MariaDB, and
  haven't set the root password yet, you should just press enter here.

  Enter current password for root (enter for none): # PRESS ENTER
  OK, successfully used password, moving on...
  
  
  Switch to unix_socket authentication [Y/n] Y
  Enabled successfully!
  Reloading privilege tables..
   ... Success!

  Change the root password? [Y/n] Y
  New password: 
  Re-enter new password: 
  Password updated successfully!
  Reloading privilege tables..
   ... Success!

  Remove anonymous users? [Y/n] Y
   ... Success!

   Disallow root login remotely? [Y/n] Y
   ... Success!

   Remove test database and access to it? [Y/n] Y
   - Dropping test database...
   ... Success!
   - Removing privileges on test database...
   ... Success!

   Reload privilege tables now? [Y/n] Y
   ... Success!
```
### MySQL database development files
```sh
## Paquete depreciado
#sudo apt-get install libmysqlclient-dev#
## Paquete equivalente
sudo apt-get install libmariadb-dev

```
### Editar la configuracion de mariadb
Agregar y guardar esto al archivo 50-server.cnf
```sh
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```
```sh
[server]
user = mysql
pid-file = /run/mysqld/mysqld.pid
socket = /run/mysqld/mysqld.sock
basedir = /usr
datadir = /var/lib/mysql
tmpdir = /tmp
lc-messages-dir = /usr/share/mysql
bind-address = 127.0.0.1
query_cache_size = 16M
log_error = /var/log/mysql/error.log

[mysqld]
innodb-file-format=barracuda
innodb-file-per-table=1
innodb-large-prefix=1
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci      
 
[mysql]
default-character-set = utf8mb4
```
Agregar y guardar esto al archivo my.cnf
```sh
sudo nano /etc/mysql/my.cnf
```
```sh
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

[mysql]
default-character-set = utf8mb4
```
Reiniciar mariadb
```sh
sudo service mysql restart
```
### Instala Redis
```sh
sudo apt-get install redis-server
```
### Instala Node.js 18.X package
```sh
sudo apt install curl 
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash
source ~/.profile
nvm install 18
```
### Instala Yarn
```sh
sudo apt-get install npm

sudo npm install -g yarn
```
### Instala wkhtmltopdf
```sh
sudo apt-get install xvfb libfontconfig wkhtmltopdf
```
### En caso de error (error: externally-managed-environment) al instalar frappe-bench ejecute el siguiente comando:
```sh
sudo mv /usr/lib/python3.11/EXTERNALLY-MANAGED /usr/lib/python3.11/EXTERNALLY-MANAGED.old
```
### En caso de no tener instalado cron
```sh
sudo apt-get update    
sudo apt-get install cron
```
### Instala frappe-bench
```sh
sudo -H pip3 install frappe-bench

bench --version
```
### Inicie frappe bench e instale la última versión de frappe
```sh
bench init frappe-bench --frappe-branch version-15 --python python3.11
```
### Otorgue los permisos adecuados al usuario para poder usar Frappe Framework
```sh
sudo chmod -R o+rx /home/NombreDelUsuario/NombreDelBench 
## Por cada bench que se instale en el dispositivo se le deberán otorgar los permisos anteriores a su dirección 
```
### Inicie frappe bench
```sh
cd frappe-bench/
bench start
```
### Cree un sitio en frappe bench
```sh
bench new-site NombreDelSitio

bench --site NombreDelSitio add-to-hosts
```



