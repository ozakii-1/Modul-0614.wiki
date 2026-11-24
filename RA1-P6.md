# Instalación de MySQL + phpMyAdmin
## Requisitos

- Tener Docker y Docker Compose instalados en Ubuntu.
- Tener Portainer instalado y accesible en `https://localhost:9443`.
- Tener el archivo `docker-compose.yml` de MySQL.
---

## Paso 1: Crear el archivo `docker-compose.yml` de MySQL

Abrimos una terminal y creamos una carpeta de trabajo:

```cmd
sudo mkdir -p /opt/mysql
```

<img width="1275" height="771" alt="image" src="https://github.com/user-attachments/assets/ab15dc60-a90a-4187-8b6a-039b4907a31c" />


```cmd
cd /opt/mysql
```

<img width="1297" height="781" alt="image" src="https://github.com/user-attachments/assets/a3cffbfb-b816-4b69-8f10-9f18d147f6f8" />

Creamos el archivo:

```cmd
sudo nano docker-compose.yml
```
Contenido del archivo:
```cmd
services:
  mysql:
    image: mysql:latest
    container_name: mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: mydb
      MYSQL_USER: user
      MYSQL_PASSWORD: userpass
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```
<img width="1285" height="782" alt="image" src="https://github.com/user-attachments/assets/936fb179-98c8-4812-9e91-e3f2e1a73777" />

## Paso 2: Levantar el contenedor de MySQL

```cmd
sudo docker compose up -d
```
<img width="1294" height="775" alt="image" src="https://github.com/user-attachments/assets/23e53fba-0d65-4756-8da3-5963e4e856bc" />

Comprobamos que el contenedor está en ejecución:

```cmd
sudo docker ps
```
<img width="1297" height="779" alt="image" src="https://github.com/user-attachments/assets/d2e1df1f-a8d0-4e3f-9626-9b41e791ab63" />

## Paso 3: Crear una red (Network) desde Portainer

Accedemos a Portainer desde el navegador:
```cmd
https://localhost:9443
```

<img width="1311" height="777" alt="image" src="https://github.com/user-attachments/assets/ae9c049f-45d7-4878-9293-905d8d79a103" />

Seguimos la ruta:

Networks → Add network

Name: mysql-net

Driver: bridge

Pulsamos Create the network.

## Paso 4: Añadir el contenedor MySQL a la red

Desde la terminal ejecutamos:

```cmd
sudo docker network connect mysql-net mysql
```


