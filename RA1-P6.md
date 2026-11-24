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
<img width="1313" height="793" alt="image" src="https://github.com/user-attachments/assets/a1fbbe6e-6bab-402a-8748-a23a77d578dc" />

## Paso 5: Crear el archivo docker-compose.yml de phpMyAdmin

Creamos una nueva carpeta:

```cmd
sudo mkdir -p /opt/phpmyadmin
cd /opt/phpmyadmin
```
<img width="1289" height="779" alt="image" src="https://github.com/user-attachments/assets/d273791d-030f-4f70-926e-23dd74bf37a8" />

Creamos el archivo:

```cmd
sudo nano docker-compose.yml
```
Contenido del archivo:

```cmd
services:
  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin
    restart: always
    ports:
      - "8080:80"
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
```
## Paso 6: Levantar el contenedor de phpMyAdmin

```cmd
sudo docker compose up -d
```
<img width="1314" height="790" alt="image" src="https://github.com/user-attachments/assets/fd656a3e-66d3-4aca-a914-702d9273cdbc" />

Comprobamos:

```cmd
sudo docker ps
```
<img width="1306" height="799" alt="image" src="https://github.com/user-attachments/assets/b9ad3797-98da-4fea-b65c-df52e32dd3fb" />

## Paso 7: Añadir el contenedor phpMyAdmin a la red

```cmd
sudo docker network connect mysql-net phpmyadmin
```
<img width="1302" height="782" alt="image" src="https://github.com/user-attachments/assets/54e93077-2c65-4eef-a15d-5073cd441aad" />

Para verificar:

```cmd
sudo docker network inspect mysql-net
```

<img width="1321" height="794" alt="image" src="https://github.com/user-attachments/assets/cebe0f1f-b219-4ff2-b685-a4717ca9274e" />

## Paso 8: Acceder a phpMyAdmin
Abrimos el navegador en:

```cmd
http://localhost:8080
```

<img width="1315" height="793" alt="image" src="https://github.com/user-attachments/assets/b3d19c77-f0af-4583-8994-698de7cbe187" />

<img width="1336" height="789" alt="image" src="https://github.com/user-attachments/assets/92a2c384-2d7f-4133-9064-754434c24965" />



