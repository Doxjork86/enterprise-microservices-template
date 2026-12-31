# 🚀 Enterprise Microservices Template

Laboratorio de una aplicación web en tres capas con Docker Compose.

usuario -> Nginx (puerto 8080) -> backend Flask + Gunicorn (8000) -> PostgreSQL

Qué incluye
Nginx: único servicio con un puerto publicado. Sirve la página estática y reenvía /api/ al backend. Sistema de archivos en solo lectura, con tmpfs para lo temporal.
Backend (Python, Flask, Gunicorn): /api/status consulta la versión de PostgreSQL. Imagen multi-stage, se ejecuta con un usuario sin privilegios y tiene límites de CPU y memoria.
PostgreSQL 15: en la red interna, con volumen para conservar los datos.
Chequeos de salud: en el backend (/health) y en la base (pg_isready). El backend espera a que la base esté sana antes de arrancar.
Secretos: se leen de un archivo .env que no se sube al repositorio.

## ⚡ Características Técnicas

* ✅ **Multi-Stage Builds:** Imágenes de Docker optimizadas (Reducción de tamaño >70%).
* ✅ **Seguridad:** Gestión de secretos vía `.env` y ejecución con usuarios no-root.
* ✅ **Resiliencia:** Implementación de `Healthchecks` nativos y auto-curación.
* ✅ **Redes Seguras:** Segregación de tráfico público vs. privado.

## 🛠️ Cómo desplegar (Local)
  1. Clonar el repositorio:

     <img width="643" height="67" alt="image" src="https://github.com/user-attachments/assets/753135d8-412a-4551-b7d4-603161773c54" />

     
  3. Crear el archivo .env con tus propios valores:

     <img width="610" height="123" alt="image" src="https://github.com/user-attachments/assets/4974b5ac-285f-4d6f-8a56-9a03ab0ec5a0" />

  4. Construir y levantar:

     <img width="584" height="61" alt="image" src="https://github.com/user-attachments/assets/26576c94-d7e5-41fa-ad62-f3f6e1f7680a" />

  5. Probar:

     <img width="606" height="38" alt="image" src="https://github.com/user-attachments/assets/d3f8e1b5-81bb-45ec-b84a-506d6baddea9" />


      **Debe devolver "status": "OK" y la versión de PostgreSQL.**
  7. Apagar (con -v también se borran los datos):

     <img width="604" height="34" alt="image" src="https://github.com/user-attachments/assets/010d8097-cc27-4e5b-bf7d-386b584f368f" />





## 🤖 CI/CD Automatizado

Con cada push a main, GitHub Actions construye la imagen del backend y la publica en Docker Hub con las etiquetas latest y el identificador del commit.

---
*Proyecto realizado como parte del Portfolio de Ingeniería DevOps de Aliexer.R.Rosabal.*
