#Primeros pasos Backup
Los sitios en Frappe Framework permiten crear _backup_ con la informacion de este sitio, ademas contiene archivos privados, publicos y la informacion de la base de datos, para realizar este _backup_ se ejecuta el siguiente comando dentro de la _bench_ donde se encuentre el sitio
```
bench --site {site} backup --with-files
```
Este comando funciona para realizar un _backup_ de los archivos de la base de datos, así como los archivos públicos y privados del sitio.
Con este comando se generarán 4 archivos importantes los cuales son:
```
Archivo de la base de datos compreso en gz
20241125_230005-simovi-database.sql.gz
Archivo json con la conexion a la base de datos
20241125_230005-simovi-site_config_backup.json
Archivo con los archivos publicos del sitio compreso en tar
20241125_082904-simovi-files.tar
Archivo con los archivos privados del sitio compreso en tar
20241125_082904-simovi-private-files.tar
```