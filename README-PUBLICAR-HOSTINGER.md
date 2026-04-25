# Publicar proyecto KARINA en Hostinger VPS con MySQL

Tu proyecto es Spring Boot + Thymeleaf + MySQL. Para Hostinger lo más recomendable es usar VPS, no hosting compartido.

## 1. Preparar el proyecto
Copia estos archivos en la raíz del proyecto, donde está `pom.xml`:

- Dockerfile
- docker-compose.yml

## 2. Subir a GitHub
Desde la carpeta del proyecto:

```bash
git init
git add .
git commit -m "Proyecto listo para publicar"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git
git push -u origin main
```

## 3. Entrar al VPS por SSH
En Hostinger copia la IP, usuario y contraseña/clave SSH. Luego en PowerShell:

```bash
ssh root@IP_DEL_VPS
```

## 4. Instalar Docker en Ubuntu VPS

```bash
apt update && apt upgrade -y
apt install -y docker.io docker-compose-plugin git
systemctl enable docker
systemctl start docker
```

## 5. Descargar el proyecto en el VPS

```bash
cd /opt
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git karina
cd karina
```

## 6. Levantar la aplicación y MySQL

```bash
docker compose up -d --build
```

Ver logs:

```bash
docker compose logs -f app
```

Probar en navegador:

```text
http://IP_DEL_VPS:8080
```

## 7. Configurar dominio con Nginx

Instala Nginx:

```bash
apt install -y nginx certbot python3-certbot-nginx
```

Crea archivo:

```bash
nano /etc/nginx/sites-available/karina
```

Pega esto cambiando `tudominio.com`:

```nginx
server {
    listen 80;
    server_name tudominio.com www.tudominio.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Activar:

```bash
ln -s /etc/nginx/sites-available/karina /etc/nginx/sites-enabled/
nginx -t
systemctl reload nginx
```

## 8. Activar HTTPS

```bash
certbot --nginx -d tudominio.com -d www.tudominio.com
```

## 9. Comandos útiles

Reiniciar:

```bash
docker compose restart
```

Actualizar cambios desde GitHub:

```bash
cd /opt/karina
git pull
docker compose up -d --build
```

Ver contenedores:

```bash
docker ps
```
