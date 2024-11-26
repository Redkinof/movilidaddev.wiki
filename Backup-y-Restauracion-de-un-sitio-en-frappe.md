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
gunzip [DATABASE BACKUP FILE.sql.gz]
tar xvf [FILES BACKUP.tar]
```

# Restore del sitio