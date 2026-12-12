# Proyecto 3er Año — Sistema Académico

Sistema de gestión académica con: 
- **Backend:** FastAPI
- **Frontend:** React + Vite
- **Base de datos:** PostgreSQL

---

## Requisitos

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (incluido en Docker Desktop)

---

## Configuracion




Copia el este archivo para las variables de entorno
```bash
cp .env.example .env
```
coloca los datos correctos (usuario, contraseña, nombre de la db)

### 2. Levantar los servicios
```bash
docker compose up --build
```


### Ayudas
```bash
# Levantar en segundo plano
docker compose up -d --build

# Detener
docker compose down

# Reconstruir un servicio
docker compose up --build backend
```