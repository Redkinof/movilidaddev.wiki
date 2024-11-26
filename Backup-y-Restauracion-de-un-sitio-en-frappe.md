#Primeros pasos Backup
Los sitios en Frappe Framework permiten crear _backup_ con la informacion de este sitio, ademas contiene archivos privados, publicos y la informacion de la base de datos, para realizar este _backup_ se ejecuta el siguiente comando dentro de la _bench_ donde se encuentre el sitio
```
bench --site {site} backup --with-files
```
Este comando funciona para realizar un _backup_ de los archivos de la base de datos, así como los archivos públicos y privados del sitio.


