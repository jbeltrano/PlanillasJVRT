# PlanillasJVRT
Este es un proyecto donde las empresas de transporte pueden adicionar el método de validación por QR a los extractos o planillas.
Este es un proyecto enfocado en la generacion de qr para los extractos o planillas, realizadas por las empresas de transporte, para que estos sean verificables.

## Desarrolladores
| Nombre | Contacto |
|--------|----------|
| Juan David Beltran Orjuela | juanpdnejoh@gmail.com |

# Base de datos local

Por ahora el repositorio incluye únicamente la infraestructura para levantar PostgreSQL 16
en Docker. La aplicación todavía no tiene un compose propio en `Project/`.

## Requisitos

- Docker Engine con Docker Compose v2 (`docker compose`).

## Configuración inicial

Copia el archivo de ejemplo y, si lo necesitas, ajusta los valores:

```bash
cp .env.example .env
```

| Variable | Descripción | Valor de ejemplo |
|----------|-------------|------------------|
| `POSTGRES_DB` | Nombre de la base de datos | `planillas_jvrt` |
| `POSTGRES_USER` | Usuario de PostgreSQL | `planillas_jvrt` |
| `POSTGRES_PASSWORD` | Contraseña del usuario | `cambia_esta_clave_local` |
| `POSTGRES_HOST_PORT` | Puerto publicado en `127.0.0.1` | `5432` |

El archivo `.env` está ignorado por Git. Las credenciales de ejemplo son solo para
desarrollo local y nunca deben reutilizarse en producción.

## Levantar la base de datos

```bash
docker compose up -d      # descarga la imagen si es necesario y arranca PostgreSQL
docker compose ps         # debe mostrar el servicio db como healthy
docker compose logs -f db # logs del contenedor
```

El puerto queda escuchando únicamente en `127.0.0.1`. Para conectarte desde el host:

```bash
psql "postgresql://planillas_jvrt:cambia_esta_clave_local@localhost:5432/planillas_jvrt"
```

También puedes abrir `psql` dentro del contenedor sin depender de `psql` instalado en el host:

```bash
docker compose exec db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

La base arranca vacía. El esquema y los datos de prueba se cargan manualmente con el
script `db/init_script.sql` (ver la siguiente sección).

## Cargar el esquema y los datos de prueba

Con el servicio `db` levantado y en estado `healthy`, ejecuta desde la raíz del
repositorio:

```bash
docker compose exec -T db \
  sh -c 'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' \
  < db/init_script.sql
```

El script es **destructivo** (elimina y vuelve a crear las tablas) y está pensado
únicamente para desarrollo local. Crea el esquema completo e inserta dos usuarios de
prueba con sus contraseñas almacenadas como hash compatible con Django:

| Usuario | Contraseña | Rol |
|---------|------------|-----|
| `admin` | `Admin#2026` | `administrador` |
| `usuario` | `Usuario#2026` | `usuario` |

Para comprobar que los usuarios quedaron cargados:

```bash
docker compose exec -T db \
  sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT nombre, tipo_usuario, is_active FROM usuario ORDER BY nombre;"'
```

Si quieres partir de una base completamente limpia y volver a cargar el script,
ejecuta `docker compose down -v`, levanta de nuevo el contenedor y repite los pasos
anteriores.

## Detener y reiniciar datos

```bash
docker compose down      # detiene el contenedor y conserva los datos
docker compose up -d     # vuelve a arrancar con los datos anteriores
docker compose down -v   # detiene el contenedor y borra el volumen de PostgreSQL
docker compose up -d     # recrea una base vacía desde cero
```

`down -v` elimina toda la información almacenada. Ten en cuenta que PostgreSQL solo aplica
las variables de `POSTGRES_DB`, `POSTGRES_USER` y `POSTGRES_PASSWORD` al crear un volumen
nuevo; si las cambias después, deberás recrear el volumen con `down -v`.

## Configuración de la aplicación Django (`Project/`)

La aplicación Django usa su propio archivo `Project/.env`, independiente del `.env` de la
raíz que utiliza Docker para PostgreSQL.

```bash
cp Project/.env.example Project/.env
```

Ajusta en `Project/.env` los valores `DB_*` para que coincidan con los del PostgreSQL
levantado (los mismos de `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` y
`POSTGRES_HOST_PORT` del `.env` raíz).

| Variable | Descripción | Valor de ejemplo |
|----------|-------------|------------------|
| `DEBUG` | Modo de depuración de Django | `True` |
| `SECRET_KEY` | Clave secreta de Django | `cambia_esta_clave` |
| `ALLOWED_HOSTS` | Hosts permitidos, separados por coma | `localhost,127.0.0.1` |
| `DB_NAME` | Nombre de la base de datos | `planillas_jvrt` |
| `DB_USER` | Usuario de PostgreSQL | `root` |
| `DB_PASSWORD` | Contraseña del usuario | `cambia_esta_clave` |
| `DB_HOST` | Host de PostgreSQL | `localhost` |
| `DB_PORT` | Puerto de PostgreSQL | `5432` |

`Project/.env` está ignorado por Git. Si Django se ejecuta en el host, `DB_HOST` debe ser
`localhost` y `DB_PORT` el puerto publicado por Docker. Si más adelante la aplicación corre
en un contenedor conectado a `planillas-jvrt-net`, usa `DB_HOST=planillas-db` y
`DB_PORT=5432`.

Instala las dependencias en el entorno virtual de `Project/` y verifica la conexión:

```bash
Project/venv/bin/pip install -r Project/requirements.txt
cd Project/planillasJVRT
../venv/bin/python manage.py check
```

## Integración futura con `Project/`

La red de Docker se llama `planillas-jvrt-net` y el servicio responde en esa red con el
alias `planillas-db`. Cuando se cree el compose de la aplicación:

- `Project/compose.yaml` solo levantará los servicios de la aplicación, sin otro PostgreSQL.
- La aplicación se conectará a `planillas-jvrt-net` como red externa.
- Dentro de Docker usará el host `planillas-db` y el puerto interno `5432`.
- Las credenciales se compartirán desde el `.env` de la raíz.
- Una aplicación ejecutada directamente en el host usará `localhost` y el valor de
  `POSTGRES_HOST_PORT`.

Así se puede detener o reconstruir la aplicación sin afectar la base de datos, y un
`docker compose down -v` ejecutado en `Project/` no borrará el volumen de PostgreSQL.
