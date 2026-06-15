# Base de datos - proyectos-civil

Base de datos PostgreSQL lista para desplegar con Docker.

## Requisitos en el servidor

- Docker
- Docker Compose (plugin `docker compose`)

## Despliegue

1. Clona/copia esta carpeta en el servidor.
2. Edita el archivo `.env` y cambia al menos `POSTGRES_PASSWORD` por una contraseña segura.
3. Levanta el servicio:

   ```bash
   docker compose up -d
   ```

Eso es todo. La base de datos `proyectos-civil` queda disponible en el puerto `5432`.

## Comandos útiles

```bash
# Ver estado
docker compose ps

# Ver logs
docker compose logs -f postgres

# Conectarse a la base de datos
docker compose exec postgres psql -U admin -d proyectos-civil

# Detener (los datos se conservan)
docker compose down

# Detener y BORRAR los datos
docker compose down -v
```

## Datos persistentes

Los datos se guardan en el volumen Docker `proyectos-civil-pgdata`, por lo que
sobreviven a reinicios y recreaciones del contenedor.

## Scripts de inicialización

Coloca archivos `.sql` o `.sh` en la carpeta `init/`. Se ejecutan **una sola vez**,
cuando la base de datos se crea por primera vez (volumen vacío).

## Conexión desde una aplicación

```
host:     <IP-del-servidor>
puerto:   5432
base:     proyectos-civil
usuario:  admin
password: el que pusiste en .env
```
