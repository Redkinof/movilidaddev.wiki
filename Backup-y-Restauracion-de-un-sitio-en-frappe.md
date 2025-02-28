# Primeros pasos Backup
Los sitios en Frappe Framework permiten crear _backup_ con la información de este sitio, además contiene archivos privados, públicos y la información de la base de datos, para realizar este _backup_ se ejecuta el siguiente comando dentro de la _bench_ donde se encuentre el sitio
```
bench --site {site} backup --with-files
```
Este comando funciona para realizar un _backup_ de los archivos de la base de datos, así como los archivos públicos y privados del sitio.
Con este comando se generarán 4 archivos importantes los cuales son:
```js
//Archivo de la base de datos compreso en gz
simovi-database.sql.gz
//Archivo json con la conexion a la base de datos
simovi-site_config_backup.json
//Archivo con los archivos publicos del sitio compreso en tar
simovi-files.tar
//Archivo con los archivos privados del sitio compreso en tar
simovi-private-files.tar
```

# Descomprimir archivos tar y gz
Para descomprimir archivos _tar_ y _gz_ se utilizan los siguientes comandos
```
gunzip {DATABASE BACKUP FILE.sql.gz}
tar xvf {FILES BACKUP.tar}
```

# Restore del sitio
El restore del sitio comienza desde el _bench_ a donde restauraremos el sitio, este sitio ya debe de haberse creado con el comando `bench new-site {site}` es entonces que luego de tener los archivos ya descargados en la ruta local ejecutaremos el siguiente comando para restaurar la información ya respaldada al sitio.

```
bench --site {sitename} --force restore {Ruta al archivo database.sql} --with-private-files {Ruta al archivo de archivos privados} --with-public-files {Ruta al archivo de archivos publicos}
```
* `{sitename}` - El nombre del sitio en uso del cual quieres restaurar la información.
* `{Ruta al archivo database.sql}` - Ruta del archivo backup de la base de datos descargada. Comúnmente con terminación `...-database.sql.gz`
* `{Ruta al archivo de archivos privados}` - Ruta del archivo de archivos privados del sitio descargado. Comúnmente con terminación `...-database.sql.gz` `...-private-files.tar`
* `{Ruta al archivo de archivos publicos}` - Ruta del archivo de archivos público del sitio descargado. Comúnmente con terminación `...-files.tar`

# Actualizacion de Doctype
Para poder actualizar el doctype de semovinay es importante contar con la cuenta de InformaticaSEMOVI de github, ya que es esencial tener el token de seguridad para acceder a esta cuenta, dentro de la ruta de git al doctype semovinay se especifica este token de acceso, permitiendo asi la actualizacion del doctype `https://<token>@github.com/dgsiDevPaula/SEMOVINAY.git` dentro de la maquina virtual colocaremos la nueva ruta con el token de acceso con el comando `git remote set-url <upstream u origin> <url>`

Para clonar la aplicacion directamente se puede usar el comando `bench get-app --branch develop --resolve-deps https://<token>@github.com/dgsiDevPaula/SEMOVINAY.git`