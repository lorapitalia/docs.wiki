# Comandos de docker
### Básicos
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
# --publish || -p <host_port>:<container_port>
docker run -p <host_port>:<container_port> <image_name>
# --detach || -d corre el contenenedor sin quedar atado a este
docler run -d -it -p 8080:80 nginx
```


## Datos en docker
Tenemos tres formar de interactuar con los datos desde el host:
* [Bind mount](https://docs.docker.com/storage/bind-mounts/)
* [Volume](https://docs.docker.com/storage/volumes/)
* Temporal File System

![enter image description here](https://docs.docker.com/storage/images/types-of-mounts-bind.png)


### Bind mount `--mount || -v`
```shell
# corro un contenedor de mongo y creo un bind mount
docker run -d -v <host_path>:<container_path> <image_name>

docker run -d \
	-it \
	--name broken-container \
	--mount type=bind,source=/tmp,target=/usr \
	nginx:latest
```

### read-only Bind mount 
```shell
docker run -d \
  -it \
  --name devtest \
  --mount type=bind,source="$(pwd)"/target,target=/app,readonly \
  nginx:latest
```

### Volumes
```shell
# Listo todos los volumenes
docker volume ls
# Crea un volumen
docker volume create <volume_name>
# Crear un contenedor con mongo y con un voumen
docker run -d --mount srt=<volume_name>,dst=<container_path>
# Ver la configuración de los volumes y Bind mount
docker inspect -f "{{json .Mounts}}" <container_id>

docker run -d \
	--name=nginxtest \
	--mount source=nginx-vol,destination=/usr/share/nginx/html \
	nginx:latest
```

### read-only Volume
```shell
docker run -d \
	--name=nginxtest \
	--mount source=nginx-vol,destination=/usr/share/nginx/html,readonly \
nginx:latest
```

## Copiar archivos entre host y contenedores
```shell
# Copiar un archivo del host al contenedor
docker cp <path_url> <container_name>:<container_path>
# Copiar un archivo del contenedor al host
docker cp <container_name>:<container_path> <host_path> 
```

## Images
```shell
# Lista todas las imagenes
docker image ls
# Descargar desde dockerhub
docker pull <image_name>:<tag_image>
docker pull debian:jessie
docker pull ubuntu:20.04
docker pull ubuntu@sha256:82becede498899ec668628e7cb0ad87b6e1c371cb8a1e597d83a47fac21d6af3
docker pull myregistry.local:5000/testing/test-image
```

## Construir una imagen a partir de ubuntu y publicarla en Docker hub
```dockerfile
FROM ubuntu:22:04
RUN echo "hola mundo" > /usr/src/hola-mundo.txt
```

```shell
# Crear una imagen propia
docker build -t <image_name>:<tag_image> <Dockerfile context>
docker build -t ubuntu:my_image .
# Correr contenedor
docker run -it <image_name>:<my_image_tag> <command>
docker run -it ubuntu:my_image bash

# Iniciar session en docker hub
docker login -u <username> -p <password>
# Verificar login
cat ~/.docker/config.json

# Crear un nuevo tag para subir a un repositorio
docker tag <image>:<tag> <username>/<image_name>:<my_image_tag>
docker tag ubuntu:my_image lorapitalia/ubuntu:my_image
# Subir una imagen
docker push <username>/<image_name>:<my_image_tag>
docker push lorapitalia/ubuntu:my_image
```
## Redes
```shell
# Lista las redes
docker network ls
# Crea una red "conectable"
docker network create --attachable <network_name>
# Inspeccionar una red
docker network inspect <network_name>
# Conectar un contenedor a la red
docker network connect <network_name> <container_name>
# Conectar un contenedor directamente a la intefaz del host
docker run -d --network host nginx
```

## Variables de entorno
```shell
# Correr un contenedor usando varibles de entorno
docker run --env MY_VAR=foo <image_name>
```

Si su imagen está etiquetada con más de una etiqueta, `docker rmi` eliminará la etiqueta, pero no la imagen.
`docker rmi my_image`
