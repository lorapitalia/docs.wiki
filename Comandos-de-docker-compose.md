# Comandos de docker compose
### Básicos
```shell
# Construir los servicios
docker-compose build
# Levantar los servicios en dettach
docker-compose up -d
# Terminar los servicios
docker-compose down
# Ver los logs en modo follow
docker-compose logs -f
# Ver los logs de un servicio
docker-compose logs <service_name>
# Corre un comando en un contenedor
docker-compose exec <service_name> <command>
# Corre un nuevo contenedor basado en un servicio
docker-compose run --rm <service_name> <command>
# Corre un nuevo contenedor basado en un servicio
docker-compose run --rm <service_name> <command>
```