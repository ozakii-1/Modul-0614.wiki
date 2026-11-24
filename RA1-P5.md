# Práctica: Instalar Portainer con Docker Compose
### Introducción
En esta práctica vamos a instalar Portainer, una interfaz web para gestionar Docker, usando Docker Compose en Ubuntu.

## Paso 1: Crear el directorio de trabajo
Abrimos una terminal y ejecutamos:
```cmd
mkdir -p /opt/portainer
```
Si da error de permisos, usamos sudo:
```cmd
sudo mkdir -p /opt/portainer
```
<img width="1664" height="1016" alt="image1" src="https://github.com/user-attachments/assets/cbb3756b-d5a7-4899-b3c9-4c1469376a34" />

## Paso 2: Crear el archivo docker-compose.yml
Nos movemos al directorio:

```cmd
cd /opt/portainer
```
Creamos el archivo con nano:

```cmd
sudo nano docker-compose.yml
```
El contenido del archivo es:

```cmd
services:
  portainer:
    image: portainer/portainer-ce:latest
    ports:
      - "9443:9443"
    restart: always
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:
```
<img width="1287" height="771" alt="image" src="https://github.com/user-attachments/assets/8b0a36cd-c608-4510-b961-899ffef39243" />

## Paso 3: Levantar el servicio
```cmd
sudo docker compose up -d
```
<img width="1291" height="776" alt="image" src="https://github.com/user-attachments/assets/2257c2b3-715e-469e-b58f-bf6f80187d41" />
## Paso 4: Comprobar que el contenedor está en ejecución
```cmd
sudo docker ps
```
Veremos el contenedor portainer con el puerto 9443 mapeado.

<img width="1292" height="775" alt="image" src="https://github.com/user-attachments/assets/f8c76376-0e96-4f2e-ba8a-1e79b73e7c2d" />

## Paso 5: Acceder a la interfaz web y obtener el token
Abrimos el navegador y vamos a:
```text
https://localhost:9443
```
<img width="1292" height="772" alt="image2" src="https://github.com/user-attachments/assets/70ed8c01-40b6-49e7-821c-6054145173de" />
Para obtener el setup token, ejecutamos en la terminal:
```cmd
docker logs portainer | grep setup_token
```
<img width="1291" height="775" alt="image" src="https://github.com/user-attachments/assets/1501f7ef-a541-462f-83f5-222b95f96e5b" />
Copiamos el token que aparece y lo pegamos en el campo Setup token de la interfaz web.

## Paso 6: Crear el usuario administrador
Rellenamos el formulario:

Username: admin

Password: (mínimo 12 caracteres)

Confirm password: repetir la contraseña

Setup token: el obtenido en el paso anterior

Pulsamos Create user.





