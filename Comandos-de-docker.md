# Comandos de docker
### Basicos
```shell
# Hola mundo con docker
docker run hello-world
# Ver contenedores corriendo
docker ps
# Ver todos los contenedores
docker ps -a
# Inspeccionar la config de un contenedor
docker inspect <id or name>
# Crear un contenedor con un nombre personalizado
docker run --name <custom_name> <image_name>
# Renombrar un contenedor
docker rename --name <old_name> <new_name>
# Eliminar un contenedor
docker rm <id or name>
# Eliminar todos los contenedores apagados
docker container prune
# Eliminar todos los contenedores
docker rm -f $(docker ps -aq)
# Dener y eliminar un contenedor
docker rm -f <id or name>
```

### Modo interactivo
```shell
# Corre el programa bash en la imagen ubuntu
docker run -it ubuntu bash
# ver información de OS ubuntu
cat /etc/lsb-release
# Ejecuta un contenedor en modo interactivo
docker run -it <image_name> <command>
```

### Exporner puertos de contenedores
```shell
docler run -

```