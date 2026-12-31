# Enterprise Microservices Template

Laboratorio de una aplicación web en tres capas con Docker Compose.

```
usuario -> Nginx (puerto 8080) -> backend Flask + Gunicorn (8000) -> PostgreSQL
```

## Qué incluye

- **Nginx:** único servicio con un puerto publicado. Sirve la página estática y reenvía `/api/` al backend. Sistema de archivos en solo lectura, con `tmpfs` para lo temporal.
- **Backend (Python, Flask, Gunicorn):** `/api/status` consulta la versión de PostgreSQL. Imagen multi-stage, se ejecuta con un usuario sin privilegios y tiene límites de CPU y memoria.
- **PostgreSQL 15:** en la red interna, con volumen para conservar los datos.
- **Chequeos de salud:** en el backend (`/health`) y en la base (`pg_isready`). El backend espera a que la base esté sana antes de arrancar.
- **Secretos:** se leen de un archivo `.env` que no se sube al repositorio.

## Cómo levantarlo

1. Clonar el repositorio:

```bash
git clone https://github.com/Doxjork86/enterprise-microservices-template.git
cd enterprise-microservices-template
```

2. Crear el archivo `.env` con tus propios valores:

```bash
cat > .env <<'FIN'
POSTGRES_DB=microservices
POSTGRES_USER=appuser
POSTGRES_PASSWORD=cambiar_esta_clave
FIN
```

3. Construir y levantar:

```bash
docker compose up -d --build
docker compose ps
```

4. Probar:

```bash
curl -s http://localhost:8080/api/status
```

Debe devolver `"status": "OK"` y la versión de PostgreSQL.

5. Apagar (con `-v` también se borran los datos):

```bash
docker compose down
```

## CI/CD

Con cada `push` a `main`, GitHub Actions construye la imagen del backend y la publica en Docker Hub con las etiquetas `latest` y el identificador del commit.

---

Proyecto de portfolio de Aliexer R. Rosabal.
