---
title: Instalación de Odoo
description: Guía completa para instalar y configurar Odoo 20 con Docker Compose y PostgreSQL
---

En este curso trabajaremos con **Odoo 20** desplegado mediante **Docker Compose**, junto con una base de datos **PostgreSQL**. Esta aproximación nos proporciona múltiples ventajas para el desarrollo:

- **Entorno consistente**: Todos trabajamos con la misma configuración
- **Aislamiento**: No afecta al sistema operativo principal
- **Portabilidad**: Funciona igual en cualquier sistema operativo
- **Reproducibilidad**: Podemos destruir y volver a crear el entorno en segundos
- **Copias de seguridad sencillas**: Odoo y PostgreSQL ofrecen herramientas de backup que funcionan igual en cualquier equipo

!!! info "¿Por qué Docker Compose?"
    Docker Compose nos permite definir toda la infraestructura de Odoo (servidor web + base de datos) en un único archivo de configuración, facilitando enormemente su gestión y despliegue.

## Métodos de Instalación

Existen varios métodos para instalar Odoo:

### 1. Instalación Nativa en Ubuntu/Debian

Odoo proporciona repositorios oficiales llamados **Nightly** que permiten instalar el sistema directamente en Ubuntu o Debian. Esta opción es válida para servidores en producción pero **no la usaremos en el curso** por las siguientes razones:

- Requiere configuración manual de dependencias
- Dificulta compartir el trabajo entre compañeros
- Problemas de compatibilidad entre diferentes sistemas
- Complica las copias de seguridad

!!! tip "Instalación nativa - Solo referencia"
    Si en el futuro necesitas instalar Odoo de forma nativa, puedes consultar el [Anexo: Instalación en Ubuntu](#anexo-instalacion-en-ubuntu) al final de este documento.

### 2. Docker Compose

**Este es el método que utilizaremos en clase**. Docker Compose nos permite:

- Desplegar Odoo y PostgreSQL con un único comando
- Separar claramente **lo que editamos** (módulos y configuración) de **los datos** que gestionan Odoo y PostgreSQL
- Trabajar en modo desarrollo con recarga automática
- Recrear el entorno desde cero sin reinstalar nada

## Conceptos previos: volúmenes y bind mounts

Los contenedores son **efímeros**: si se eliminan, todo lo que había dentro se pierde. Para conservar información, Docker ofrece dos mecanismos:

| Mecanismo | Qué es | Cuándo lo usamos |
|-----------|--------|------------------|
| **Volumen con nombre** | Almacenamiento gestionado por Docker (no ves la carpeta directamente) | Datos internos: base de datos de PostgreSQL y ficheros de Odoo (*filestore*, sesiones) |
| **Bind mount** | Una carpeta de tu equipo montada dentro del contenedor | Lo que tú editas: módulos (`addons`) y configuración (`odoo.conf`) |

!!! info "¿Por qué volúmenes con nombre para los datos?"
    Es la opción que recomiendan las imágenes oficiales de Odoo y PostgreSQL. Evita problemas de permisos entre tu usuario y el usuario interno del contenedor, y es más rápida en Windows y macOS que montar la base de datos en una carpeta local.

## Instalación con Docker Compose

### Prerrequisitos

Antes de comenzar, asegúrate de tener instalado:

- **Docker**: [Guía de instalación oficial](https://docs.docker.com/engine/install/)
- **Docker Compose**: Viene incluido con Docker Desktop y con los paquetes actuales de Docker Engine (comando `docker compose`, sin guion)
- **Editor de código**: Recomendamos Visual Studio Code

!!! warning "Verifica la instalación"
    Comprueba que Docker está correctamente instalado ejecutando:
    ```bash
    docker --version
    docker compose version
    ```

### Requisitos de Odoo 20

| Componente | Versión mínima | Qué usamos |
|------------|----------------|------------|
| Python | 3.12 | El que trae la imagen `odoo:20` (Ubuntu 24.04) |
| PostgreSQL | **16** | `postgres:17` |

!!! danger "PostgreSQL 16 o superior"
    Odoo 20 **no funciona** con PostgreSQL 15 o anteriores. Además, unos datos creados con una versión de PostgreSQL no se pueden abrir directamente con otra versión mayor: si vienes de un entorno anterior, empieza con una base de datos nueva o migra mediante una copia de seguridad (ver [Copias de Seguridad](#copias-de-seguridad)).

### Estructura del Proyecto

Vamos a crear una estructura de carpetas organizada para nuestro entorno de desarrollo de Odoo:

```
proyecto-odoo/
├── docker-compose.yml          # Configuración de los contenedores
└── data/
    ├── addons/                 # Nuestros módulos personalizados   (bind mount)
    ├── odoo_config/
    │   └── odoo.conf           # Configuración de Odoo             (bind mount)
    └── backups/                # Copias de seguridad de la BD      (carpeta local)
```

Los datos de PostgreSQL y el *filestore* de Odoo **no aparecen aquí**: viven en volúmenes gestionados por Docker (`db-data` y `odoo-data`).

### Paso 1: Crear la Estructura de Carpetas

Crea una carpeta para tu proyecto y la estructura básica:

```bash
mkdir proyecto-odoo
cd proyecto-odoo
mkdir -p data/addons data/odoo_config data/backups
```

!!! warning "Crea las carpetas antes de arrancar"
    Si una carpeta de un bind mount no existe, Docker la crea automáticamente pero con propietario `root`, y después no podrás editar su contenido con tu usuario. Créalas siempre tú antes del primer `docker compose up`.

### Paso 2: Crear el archivo docker-compose.yml

Crea un archivo llamado `docker-compose.yml` en la raíz del proyecto con el siguiente contenido:

```yaml
services:
  # Servicio web: Odoo
  odoo_dev_dam:
    # Imagen oficial de Docker Hub
    image: odoo:20
    container_name: odoo_dev_dam
    # Esperamos a que PostgreSQL acepte conexiones (no solo a que arranque el contenedor)
    depends_on:
      postgres_dev_dam:
        condition: service_healthy
    # El puerto 8069 del contenedor se mapea con el 8069 del anfitrión:
    # accederemos a Odoo mediante http://localhost:8069
    ports:
      - "8069:8069"
    volumes:
      # Volumen con nombre: filestore (adjuntos, imágenes) y sesiones de Odoo
      - odoo-data:/var/lib/odoo
      # Bind mounts: lo que editamos nosotros
      - ./data/odoo_config:/etc/odoo
      - ./data/addons:/mnt/extra-addons
    # Parámetros al arrancar Odoo (la imagen ya usa /etc/odoo/odoo.conf por defecto)
    command: --dev=all

  # Servicio de base de datos: PostgreSQL
  postgres_dev_dam:
    # Odoo 20 exige PostgreSQL >= 16.
    # NO usar postgres:18 con este montaje: la 18 cambia la ruta interna de datos.
    image: postgres:17
    container_name: postgres_dev_dam
    # Acceso a la BD desde el propio equipo (DBeaver, pgAdmin...). Solo localhost.
    ports:
      - "127.0.0.1:5432:5432"
    environment:
      - POSTGRES_USER=odoo
      - POSTGRES_PASSWORD=odoo
      - POSTGRES_DB=postgres
    volumes:
      # Volumen con nombre: datos de PostgreSQL
      - db-data:/var/lib/postgresql/data
    # Comprobación de salud: Odoo no arranca hasta que la BD responde
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U odoo -d postgres"]
      interval: 5s
      timeout: 5s
      retries: 20

# Declaración de los volúmenes con nombre
volumes:
  odoo-data:
  db-data:
```

!!! info "Explicación de la configuración"
    - **odoo_dev_dam**: Contenedor con el servidor Odoo
    - **postgres_dev_dam**: Contenedor con la base de datos PostgreSQL
    - **depends_on + healthcheck**: Odoo espera a que PostgreSQL esté realmente listo
    - **volumes**: `odoo-data` y `db-data` guardan los datos; `./data/...` son las carpetas que editamos
    - **--dev=all**: Activa el modo desarrollo con recarga automática
    - **Red**: No hace falta declararla; Docker Compose crea una red interna en la que cada servicio es accesible por su nombre (por eso Odoo encuentra la base de datos como `postgres_dev_dam`)

!!! tip "Docker Compose y los nombres"
    Los comandos `docker compose ...` usan el **nombre del servicio** y los comandos `docker ...` el **nombre del contenedor**. En nuestro caso hemos hecho que coincidan (`odoo_dev_dam` y `postgres_dev_dam`) para no tener que recordar dos nombres.

### Paso 3: Crear el Archivo de Configuración

Al montar `./data/odoo_config` en `/etc/odoo` sustituimos la configuración que trae la imagen, así que debemos crear nuestro propio `odoo.conf` en la carpeta `data/odoo_config/`:

```bash
nano data/odoo_config/odoo.conf
```

O créalo con tu editor favorito y pega el siguiente contenido:

```properties
[options]
; ------------------------------------------------------------------
;  Clave Maestra: ¡CAMBIA ESTO POR UNA CONTRASEÑA SEGURA!
; ------------------------------------------------------------------
admin_passwd = Clave_Maestra_Segura_1234

; ------------------------------------------------------------------
;  Rutas de Addons
; ------------------------------------------------------------------
; Carpeta donde están nuestros módulos (./data/addons en el anfitrión).
; Los módulos oficiales de Odoo se añaden automáticamente.
addons_path = /mnt/extra-addons

; ------------------------------------------------------------------
;  Rutas de Datos
; ------------------------------------------------------------------
; Directorio principal de datos (filestore, sesiones). Es el volumen odoo-data.
data_dir = /var/lib/odoo

; ------------------------------------------------------------------
;  Red
; ------------------------------------------------------------------
; ¡Imprescindible en Docker! En Odoo 20 el valor por defecto es 127.0.0.1
; y Odoo no sería accesible desde fuera del contenedor.
http_interface = 0.0.0.0

; ------------------------------------------------------------------
;  Conexión a la Base de Datos
; ------------------------------------------------------------------
; Estos valores DEBEN coincidir con el servicio PostgreSQL del docker-compose.yml
db_host = postgres_dev_dam
db_port = 5432
db_user = odoo
db_password = odoo
```

!!! warning "Importante: Clave Maestra"
    La **clave maestra** (`admin_passwd`) protege las operaciones críticas como crear, copiar, restaurar o eliminar bases de datos. **Cámbiala por una contraseña segura**.

!!! info "Explicación de la configuración"
    - **admin_passwd**: Contraseña maestra para la gestión de bases de datos
    - **addons_path**: Rutas donde Odoo busca módulos personalizados
    - **data_dir**: Directorio principal de datos de Odoo
    - **http_interface**: Interfaz de red en la que escucha Odoo (`0.0.0.0` = todas)
    - **db_host/db_port/db_user/db_password**: Conexión con PostgreSQL

!!! question "¿Por qué la conexión a la BD está en `odoo.conf` y no en el `docker-compose.yml`?"
    La imagen de Odoo también admite las variables de entorno `HOST`, `USER` y `PASSWORD`, pero solo las aplica al arrancar el servidor. Los comandos que lanzamos después con `docker exec` (por ejemplo `odoo shell` o la actualización de módulos por línea de comandos) leen únicamente `odoo.conf`. Teniendo la conexión en un solo sitio, todo funciona igual.

### Paso 4: Arrancar los Contenedores

Desde la carpeta del proyecto (donde está `docker-compose.yml`):

```bash
docker compose up -d
```

- `up` crea y arranca los contenedores (y descarga las imágenes la primera vez).
- `-d` (*detached*) los deja funcionando en segundo plano y nos devuelve la terminal.

### Paso 5: Verificar que Todo Funciona

Comprueba que los contenedores están en ejecución:

```bash
docker compose ps
```

Deberías ver los dos contenedores en estado `Up`, y PostgreSQL además como `(healthy)`:

<figure markdown="span" align="center">
  ![Image title](./imgs/odoo/docker-compse-up-d.png){ width="85%"  }
  <figcaption>Arranque contenedores Odoo.</figcaption>
</figure>

En los logs de Odoo deberías ver una línea como `HTTP service running on 0.0.0.0:8069`:

```bash
docker logs odoo_dev_dam -f
```

!!! tip "Aviso sobre `/mnt/extra-addons`"
    Mientras la carpeta `data/addons` esté vacía, verás en los logs el aviso `invalid addons directory '/mnt/extra-addons', skipped`. Es normal: Odoo ignora las carpetas de addons sin ningún módulo. Cuando crees tu primer módulo, reinicia Odoo y el aviso desaparecerá.

### Paso 6: Acceder a Odoo

Abre tu navegador y ve a: **http://localhost:8069**

<figure markdown="span" align="center">
  ![Image title](./imgs/odoo/odoo_crear_bbdd_inicial.png){ width="85%"  }
  <figcaption>Primer arranque de Odoo.</figcaption>
</figure>

Deberías ver la pantalla de creación de base de datos de Odoo.

!!! warning "Primera configuración"
    - **Master Password**: La clave maestra que pusiste en `admin_passwd` del fichero `odoo.conf`
    - **Database Name**: Elige un nombre descriptivo (ej: `proyecto_dam`)
    - **Email**: Login del usuario administrador
    - **Password**: Contraseña para el usuario administrador
    - **Language**: Español
    - **Country**: Spain
    - **Demo data**: ✅ Marca esta opción para tener datos de ejemplo. Es muy útil para hacer pruebas, puesto que Odoo carga datos de demostración. Si hacemos una instalación para producción no es aconsejable activarla.

## Modo Desarrollo en Odoo

La configuración que hemos preparado incluye el parámetro `--dev=all`, que activa varias funcionalidades pensadas para desarrollar.

### Opciones del Modo Desarrollo

| Opción | Descripción |
|--------|-------------|
| **all** | Equivale a `xml,reload,qweb,access` |
| **xml** | Lee las vistas y plantillas directamente de los archivos XML en lugar de la base de datos |
| **reload** | Reinicia el servidor al detectar cambios en archivos Python |
| **qweb** | Permite depurar plantillas QWeb con `t-debug` |
| **access** | Muestra en el log la traza completa de los errores de permisos (AccessError) |
| **werkzeug** | Muestra la traza completa de los errores en la página web (no incluida en `all`) |

Se pueden combinar varias separándolas por comas, por ejemplo `--dev=all,werkzeug`.

!!! warning "Solo para desarrollo"
    **Nunca uses `--dev` en producción**. Estas opciones reducen el rendimiento y exponen información sensible de depuración.

### Limitaciones del Modo --dev=all

El modo desarrollo tiene algunas limitaciones importantes:

- ✅ **Sí recarga código Python** automáticamente (reinicia el servidor)
- ✅ **Sí actualiza el contenido de las vistas** que ya existen al recargar la página
- ❌ **No crea nuevos modelos o campos** en la base de datos
- ❌ **No carga XML nuevos** (vistas, menús, acciones o datos que aún no existían)
- ❌ **No aplica cambios de permisos** (ficheros de `security/`)

Para todo lo marcado con ❌ necesitarás **actualizar el módulo** (lo veremos más adelante).

## Trabajando con el Sistema

### Ver los Logs

Para ver los mensajes de log de Odoo en tiempo real:

```bash
docker logs odoo_dev_dam -f
```

El parámetro `-f` (follow) mantiene el log abierto mostrando mensajes nuevos. Para salir, pulsa `Ctrl+C`.

### Parar el Sistema

Para parar simplemente:

```bash
docker compose stop
```

Esto detiene los contenedores sin eliminar nada.

Si hacemos:

```bash
docker compose down
```

Esto para y elimina los contenedores, pero **mantiene los datos** en los volúmenes con nombre y en las carpetas locales.

### Reiniciar Odoo

Si lo hemos parado anteriormente mediante `stop`, ahora simplemente hacemos:

```bash
docker compose start
```

Si en un momento determinado necesitamos reiniciar Odoo (sin tocar la base de datos):

```bash
docker compose restart odoo_dev_dam
```

### Empezar de Cero

Para eliminar el entorno completo **incluidos todos los datos**:

```bash
docker compose down -v
docker compose up -d
```

!!! danger "`-v` borra los datos"
    La opción `-v` elimina los volúmenes con nombre (`db-data` y `odoo-data`): **todas las bases de datos y ficheros de Odoo se pierden**. Tus módulos (`data/addons`) y tu configuración (`data/odoo_config`) se conservan porque están en tu equipo. Haz una copia de seguridad antes si la necesitas.

### Acceder a la Base de Datos

Si necesitas ejecutar comandos SQL directamente en PostgreSQL:

```bash
docker exec -it postgres_dev_dam psql -U odoo -d postgres
```

Comandos útiles de PostgreSQL:

```sql
\l                          -- Listar bases de datos
\c nombre_base_datos        -- Conectar a una base de datos
\dt                         -- Listar tablas
\q                          -- Salir
```

<figure markdown="span" align="center">
  ![Image title](./imgs/odoo/conectar_con_base_datos.png){ width="85%"  }
  <figcaption>Prueba de conexión con la base de datos PostgreSQL.</figcaption>
</figure>

También puedes conectarte con un cliente gráfico (DBeaver, pgAdmin...) a `localhost:5432` con usuario `odoo` y contraseña `odoo`.

### Ver los Volúmenes

Para ver los volúmenes que ha creado Docker Compose:

```bash
docker volume ls
```

Su nombre lleva delante el de la carpeta del proyecto, por ejemplo `proyecto-odoo_db-data` y `proyecto-odoo_odoo-data`.

### Listar IPs de los Contenedores

Para ver las direcciones IP de los contenedores:

```bash
docker ps -q | xargs -n 1 docker inspect --format '{{.Name}} - {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
```

<figure markdown="span" align="center">
  ![Image title](./imgs/odoo/listado_ip_contenedores.png){ width="85%"  }
  <figcaption>Salida del comando mostrando IPs de contenedores.</figcaption>
</figure>

## Copias de Seguridad

Como los datos están en volúmenes gestionados por Docker, las copias se hacen con las herramientas de Odoo y de PostgreSQL. Hay dos opciones:

| Método | Incluye | Uso recomendado |
|--------|---------|-----------------|
| Gestor de bases de datos de Odoo | Base de datos **y** filestore (adjuntos, imágenes) | Copia completa de un proyecto, entrega de trabajos |
| `pg_dump` | Solo la base de datos | Copias rápidas, pruebas de SQL |

### Opción 1: Backup desde la interfaz web (recomendada)

1. Ve a http://localhost:8069/web/database/manager
2. Pulsa **Backup** en la base de datos que quieras copiar
3. Introduce la clave maestra, elige el formato **zip** y deja marcada la opción **Include filestore**
4. El navegador descargará un fichero `.zip`

Para recuperarla, en la misma pantalla pulsa **Restore Database** y sube el `.zip`.

### Opción 2: Backup con pg_dump

Generamos el fichero directamente en la carpeta `data/backups` de nuestro equipo:

```bash
docker exec postgres_dev_dam pg_dump -U odoo -Fc -d nombre_base_datos > data/backups/backup_$(date +%Y%m%d).dump
```

Para restaurarla en una base de datos nueva:

```bash
docker exec postgres_dev_dam createdb -U odoo nombre_nueva
docker exec -i postgres_dev_dam pg_restore -U odoo -d nombre_nueva --no-owner < data/backups/backup_20261123.dump
```

!!! warning "pg_dump no incluye el filestore"
    Una base de datos restaurada con `pg_dump` no tendrá las imágenes ni los adjuntos. Si los necesitas, usa la Opción 1.

## Comandos Útiles - Cheatsheet

### Gestión de Contenedores

| Comando | Descripción |
|---------|-------------|
| `docker compose up -d` | Iniciar sistema |
| `docker compose stop` | Parar sistema (sin eliminar contenedores) |
| `docker compose down` | Parar y eliminar contenedores (conserva datos) |
| `docker compose down -v` | Eliminar contenedores **y datos** |
| `docker compose ps` | Ver estado de contenedores |
| `docker compose restart odoo_dev_dam` | Reiniciar solo Odoo |
| `docker logs odoo_dev_dam -f` | Ver logs de Odoo |

### Trabajo con Módulos

| Comando | Descripción |
|---------|-------------|
| `docker compose exec --user "$(id -u):$(id -g)" odoo_dev_dam odoo scaffold modulo /mnt/extra-addons` | Crear módulo (con tu usuario como propietario) |
| `docker exec -it odoo_dev_dam odoo shell -d basedatos --no-http` | Abrir shell Python de Odoo |

!!! info "¿Por qué `--user` en el scaffold?"
    El contenedor de Odoo se ejecuta con su propio usuario interno (`odoo`). Si lanzas el scaffold sin `--user`, los ficheros del módulo serán de ese usuario y no podrás editarlos desde tu equipo. Con `--user "$(id -u):$(id -g)"` se crean con tu usuario. En Windows con Docker Desktop no es necesario: quita esa opción.

### Base de Datos

| Comando | Descripción |
|---------|-------------|
| `docker exec -it postgres_dev_dam psql -U odoo -d postgres` | Conectar a PostgreSQL |
| `docker exec postgres_dev_dam pg_dump -U odoo -Fc -d bd > data/backups/bd.dump` | Backup de BD |

## Solución de Problemas

### El puerto 8069 está ocupado

**Error**: `Bind for 0.0.0.0:8069 failed: port is already allocated`

**Solución**: Cambia el puerto del anfitrión en `docker-compose.yml`:
```yaml
ports:
  - "8070:8069"  # Usa el puerto 8070 en lugar de 8069
```

### No puedo acceder a http://localhost:8069

1. Comprueba que el contenedor está en marcha: `docker compose ps`
2. Revisa los logs: `docker logs odoo_dev_dam`
3. Si en los logs aparece `HTTP service running on 127.0.0.1:8069`, falta `http_interface = 0.0.0.0` en `odoo.conf`

### No se ven los cambios en el módulo

1. Verifica que el archivo esté guardado
2. Reinicia Odoo: `docker compose restart odoo_dev_dam`
3. Actualiza el módulo desde la interfaz web
4. Verifica los logs: `docker logs odoo_dev_dam -f`

### No puedo editar los ficheros de un módulo

Los ficheros pertenecen a otro usuario (normalmente porque se crearon desde el contenedor sin `--user`). Recupera la propiedad desde tu equipo:

```bash
sudo chown -R $(id -u):$(id -g) data/addons
```

### Contenedor no arranca

1. Ver los logs:
   ```bash
   docker logs odoo_dev_dam
   docker logs postgres_dev_dam
   ```
2. Si hay error de configuración, verificar `odoo.conf`
3. Si PostgreSQL indica que los datos son de otra versión (`database files are incompatible with server`), el volumen `db-data` se creó con otra versión de PostgreSQL. Haz copia de seguridad si la necesitas y empieza de cero con `docker compose down -v`.

### Olvidé la contraseña de admin

**Solución desde PostgreSQL**:

```bash
docker exec -it postgres_dev_dam psql -U odoo -d nombre_base_datos
```

```sql
UPDATE res_users SET password='nueva_password' WHERE login='admin';
\q
```

Odoo acepta la contraseña en texto plano y la cifra automáticamente en el siguiente inicio de sesión.

---

## Anexo: Instalación en Ubuntu

!!! warning "Solo como referencia"
    Esta sección es únicamente informativa. **No la uses en el curso**.

Si en el futuro necesitas instalar Odoo de forma nativa en Ubuntu/Debian (necesitarás PostgreSQL 16 o superior):

- **Configurar Locales**

```bash
sudo dpkg-reconfigure locales
```

Selecciona `es_ES.UTF-8` como idioma por defecto.

- **Añadir Repositorio de Odoo**

```bash
sudo apt-get install ca-certificates
wget -O - https://nightly.odoo.com/odoo.key | sudo gpg --dearmor -o /usr/share/keyrings/odoo-archive-keyring.gpg
echo 'deb [signed-by=/usr/share/keyrings/odoo-archive-keyring.gpg] https://nightly.odoo.com/20.0/nightly/deb/ ./' | sudo tee /etc/apt/sources.list.d/odoo.list
sudo apt-get update && sudo apt-get install odoo
```

- **Configurar Usuario Odoo**

```bash
sudo passwd odoo
sudo usermod -s /bin/bash odoo
```

- **Iniciar Servicio**

```bash
sudo systemctl start odoo
sudo systemctl enable odoo
```

Accede en: http://localhost:8069

Para más detalles sobre instalación nativa, consulta la [documentación oficial de Odoo](https://www.odoo.com/documentation/20.0/administration/on_premise/packages.html).

---

## Referencias

- [Documentación oficial de Odoo 20](https://www.odoo.com/documentation/20.0/)
- [Odoo Developer Documentation](https://www.odoo.com/documentation/20.0/developer.html)
- [Docker Hub - Imagen oficial de Odoo](https://hub.docker.com/_/odoo/)
- [Docker Hub - Imagen oficial de PostgreSQL](https://hub.docker.com/_/postgres/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Docker - Volúmenes](https://docs.docker.com/engine/storage/volumes/)
