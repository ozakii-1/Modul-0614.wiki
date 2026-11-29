## Paso 1: Crear la estructura de carpetas de PHP (/opt/php)
Creamos las carpetas /opt/php y /opt/php/src:
```cmd
sudo mkdir -p /opt/php/src
cd /opt/php
```
Copiamos el contenido de pagina exemple/backend/ (login.php, me.php, logout.php y la carpeta includes/) dentro de /opt/php/src/.

<img width="1283" height="768" alt="image" src="https://github.com/user-attachments/assets/8871e0d7-4a1e-49e0-bb6a-25010d0d74f6" />

## Paso 2: Crear el Dockerfile de PHP
Creamos /opt/php/Dockerfile para instalar las extensiones pdo, pdo_mysql y mysqli:

```cmd
sudo nano /opt/php/Dockerfile
```

Contenido del archivo:

```cmd
FROM php:8.2-fpm
RUN docker-php-ext-install pdo pdo_mysql mysqli
```

<img width="1289" height="774" alt="image" src="https://github.com/user-attachments/assets/89339edc-c9cf-46f3-a580-42ddaaa0097d" />

## Paso 3: Crear el archivo .env de PHP

Creamos /opt/php/.env adaptado a los datos de nuestro contenedor mysql y al archivo init.sql:

```cmd
sudo nano /opt/php/.env
```
<img width="1287" height="767" alt="image" src="https://github.com/user-attachments/assets/cf27f197-ef7f-4fee-a51f-c86e4f79eb70" />

Contenido del archivo:
```cmd
DB_HOST=mysql
DB_NAME=app_db
DB_USER=app_user
DB_PASS=cambia_esta_password_app
```
<img width="1289" height="769" alt="image" src="https://github.com/user-attachments/assets/f49bd186-e9ec-46df-84a8-b5be628b84ae" />

## Paso 4: Crear el docker-compose.yml de PHP y levantar el contenedor

Creamos /opt/php/docker-compose.yml:

```cmd
sudo nano /opt/php/docker-compose.yml
```
Contenido del archivo:

```cmd
services:
  php:
    build: .
    container_name: php
    restart: always
    env_file:
      - .env
    volumes:
      - ./src:/var/www/html
    networks:
      - mysql-net

networks:
  mysql-net:
    external: true
```

<img width="1304" height="779" alt="image" src="https://github.com/user-attachments/assets/3e329026-3595-44f7-b400-dffe72d49560" />

Construimos y levantamos el contenedor:

```cmd
cd /opt/php
sudo docker compose up -d --build
```
<img width="1295" height="782" alt="image" src="https://github.com/user-attachments/assets/7dd42ae6-fef8-4bbd-9722-bbd52a27737c" />

Comprobamos que el contenedor php está en ejecución y conectado a mysql-net:

```cmd
sudo docker ps
```

<img width="1297" height="774" alt="image" src="https://github.com/user-attachments/assets/1561d21a-d18c-40f6-adf2-18b6f9fb5b36" />

## Paso 5: Configurar Nginx (/opt/nginx) para el frontend y PHP-FPM

Creamos la carpeta de trabajo de Nginx y copiamos el contenido de pagina exemple/frontend/ (index.html, css/, js/) en /opt/nginx/html/:

```cmd
sudo mkdir -p /opt/nginx/html
cd /opt/nginx
```

<img width="1321" height="780" alt="image" src="https://github.com/user-attachments/assets/e6ab5d46-d3f1-47ff-a2f9-519c67abc827" />

Creamos el archivo de configuración /opt/nginx/default.conf para servir el frontend y redirigir las llamadas /api/*.php al contenedor php:

```cmd
sudo nano /opt/nginx/default.conf
```
Contenido del archivo:

```cmd
server {
    listen 80;
    server_name localhost;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location ~ ^/api/includes/ {
        deny all;
    }

    location ~ ^/api/(.+\.php)$ {
        include fastcgi_params;
        fastcgi_pass php:9000;
        fastcgi_param SCRIPT_FILENAME /var/www/html/$1;
    }
}
```

<img width="1310" height="795" alt="image" src="https://github.com/user-attachments/assets/0b28b488-dfc3-4f66-8dca-c042b092feda" />

Modificamos /opt/nginx/docker-compose.yml para montar el frontend, default.conf, la carpeta /opt/php/src y conectar Nginx a mysql-net:

```cmd
sudo nano /opt/nginx/docker-compose.yml
```
Contenido del archivo:

```cmd
services:
  nginx:
    image: nginx:alpine
    container_name: nginx
    restart: always
    ports:
      - "80:80"
    volumes:
      - ./html:/usr/share/nginx/html
      - ./default.conf:/etc/nginx/conf.d/default.conf
      - /opt/php/src:/var/www/html
    networks:
      - mysql-net

networks:
  mysql-net:
    external: true
```
<img width="1316" height="784" alt="image" src="https://github.com/user-attachments/assets/a53cbb2b-6bbd-4160-9914-6a273af2b932" />

Levantamos de nuevo el contenedor de Nginx aplicando los cambios:

```cmd
cd /opt/nginx
sudo docker compose up -d --force-recreate
```

<img width="1336" height="795" alt="image" src="https://github.com/user-attachments/assets/deb370f2-fdbb-4add-b1bf-4bd26c67428b" />

Comprobamos todos los contenedores en ejecución y la red mysql-net:

```cmd
sudo docker ps
sudo docker network inspect mysql-net
```

<img width="1378" height="809" alt="image" src="https://github.com/user-attachments/assets/405ff20d-37d7-45c0-804e-9cd30b1fce01" />

## Paso 6: Importar init.sql y crear mi usuario en la tabla usuarios

Importamos init.sql en el contenedor mysql (o desde phpMyAdmin en http://localhost:8080 → Importar):

```cmd
sudo docker exec -i mysql mysql -uroot -prootpass < init.sql
```
Generamos el hash bcrypt de la contraseña usando el contenedor php:

```cmd
sudo docker exec php php -r "echo password_hash('Wassim1234!', PASSWORD_BCRYPT) . PHP_EOL;"
```
<img width="1319" height="804" alt="image" src="https://github.com/user-attachments/assets/e9a22c7e-97fc-484f-b951-4db1ecfef8af" />

Insertamos el usuario wassim en la tabla app_db.usuarios (desde terminal o desde la pestaña SQL de phpMyAdmin):

```cmd
sudo docker exec -it mysql mysql -uroot -prootpass -e "
USE app_db;
INSERT INTO usuarios (usuario, email, password_hash)
VALUES ('wassim', 'wassim@example.com', 'HASH_GENERADO_AQUI');
"
```

<img width="1333" height="814" alt="image" src="https://github.com/user-attachments/assets/a5042953-3367-4aed-a9ed-2cd0432ae426" />


## Paso 7: Iniciar sesión y captura del mensaje de bienvenida

`Abrimos el navegador en:http://localhost`
<img width="1316" height="805" alt="image" src="https://github.com/user-attachments/assets/b8dbe678-463b-40e5-ab7d-07a1fb06a2ee" />

<img width="1323" height="802" alt="image" src="https://github.com/user-attachments/assets/cae60a69-15b5-497f-bcaf-90a2b1e15cc4" />



