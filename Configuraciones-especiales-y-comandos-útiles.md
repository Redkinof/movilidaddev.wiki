### Migrar solo un sitio en especifico, mientras el sevidor de desarrollo este activo.
```sh
bench -- site NombreDelSitio migrate
```
### Comando para cambiar a producción el sitio
```sh
cd frappe-bench
sudo bench setup production NombreDelUsuario
bench restart
##En caso de error al ejecutar "bench restart" volver a ejecutar "sudo bench setup production NombreDelUsuario" para solucionarlo
```
### Comando para salir de produccion y entrar a desarrollo
```sh
cd frappe-bench
sudo bench disable-production
```