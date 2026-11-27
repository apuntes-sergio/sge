---
title: Arquitectura de Odoo
description: Comprensión de la arquitectura y componentes fundamentales de Odoo 20
---

Antes de comenzar a desarrollar módulos en **Odoo**, es fundamental comprender su arquitectura para entender cómo funciona el sistema y cómo debemos programar utilizando el framework que nos proporciona.

El conocimiento de la arquitectura nos permitirá:

- Comprender el flujo de datos en el sistema
- Utilizar correctamente el framework de desarrollo
- Diseñar módulos eficientes y bien estructurados
- Diagnosticar y resolver problemas más fácilmente

## Visión General de la Arquitectura

### Arquitectura de Tenencia Múltiple

Odoo implementa una **arquitectura de tenencia múltiple** (*multi-tenancy*), lo que significa que:

- Un único servidor de Odoo puede servir a múltiples clientes
- Cada cliente tiene su propia base de datos independiente
- El código y los recursos del servidor (memoria, CPU) se comparten entre todas las bases de datos
- Cada base de datos está completamente aislada de las demás

```text
                    ┌─────────────────────────┐
                    │   Servidor Odoo         │
                    │   (Código compartido)   │
                    └───────────┬─────────────┘
                                │
                ┌───────────────┼───────────────┐
                │               │               │
          ┌─────▼──────┐   ┌────▼──────┐  ┌─────▼─────┐
          │ Cliente A  │   │ Cliente B │  │ Cliente C │
          │  (BD 1)    │   │  (BD 2)   │  │  (BD 3)   │
          └────────────┘   └───────────┘  └───────────┘
```

!!! info "Ventajas de Multi-Tenancy"
    - Menor coste de infraestructura
    - Actualizaciones centralizadas: se actualiza el código una vez para todos
    - Mantenimiento simplificado

!!! note "No confundir con multiempresa"
    Además de tener varias bases de datos, Odoo es **multiempresa**: dentro de **una misma base de datos** pueden convivir varias empresas (por ejemplo, un grupo empresarial con varias sociedades) que comparten usuarios y datos según se configure. Son dos conceptos distintos:

    - **Multi-tenancy**: varias bases de datos aisladas en un mismo servidor.
    - **Multiempresa**: varias empresas dentro de una misma base de datos.

### Arquitectura en Tres Capas

Desde el punto de vista del despliegue, Odoo sigue una **arquitectura en tres capas** (*three-tier*):

```text
          ┌─────────────────────────────────────────────────────┐
          │              CAPA DE PRESENTACIÓN                   │
          │          (Cliente web, en el navegador)             │
          │  ┌──────────────────────────────────────────────┐   │
          │  │  JavaScript (OWL), plantillas QWeb, CSS      │   │
          │  └──────────────────────────────────────────────┘   │
          └─────────────────────────┬───────────────────────────┘
                                    │  HTTP (JSON-RPC)
          ┌─────────────────────────▼───────────────────────────┐
          │           CAPA DE LÓGICA DE NEGOCIO                 │
          │              (Servidor Odoo, Python)                │
          │  ┌──────────────────────────────────────────────┐   │
          │  │  Módulos: modelos, lógica de negocio, ORM,   │   │
          │  │  controladores HTTP, seguridad               │   │
          │  └──────────────────────────────────────────────┘   │
          └─────────────────────────┬───────────────────────────┘
                                    │  SQL (generado por el ORM)
          ┌─────────────────────────▼───────────────────────────┐
          │                 CAPA DE DATOS                       │
          │                  (PostgreSQL)                       │
          │  ┌──────────────────────────────────────────────┐   │
          │  │        Tablas, relaciones, datos             │   │
          │  └──────────────────────────────────────────────┘   │
          └─────────────────────────────────────────────────────┘
```

- La **capa de presentación** se ejecuta en el navegador del usuario y solo se encarga de mostrar datos y recoger acciones.
- La **capa de lógica** es el servidor Odoo: aquí viven nuestros módulos y aquí se toman todas las decisiones (qué se guarda, quién puede verlo, qué se calcula).
- La **capa de datos** es PostgreSQL. Nunca accedemos a ella directamente desde la presentación: siempre pasamos por el servidor.

Dentro de la capa de lógica, cada módulo se organiza siguiendo el patrón **MVC**, que veremos a continuación.

Otra forma de ver esta arquitectura es la que representa la siguiente imagen:

<figure markdown="span" align="center">
  ![Image title](./imgs/desarrollo/Diagrama_MVC.jpg){ width="65%"  }
  <figcaption>Diagrama Modelo - Vista - Controlador en Odoo</figcaption>
</figure>

## Componentes Fundamentales

### 1. ORM (Object-Relational Mapping)

El **ORM** es el corazón de Odoo. Proporciona una capa de abstracción entre las clases Python y las tablas de PostgreSQL. Sus **funciones principales** son:

- **Mapea automáticamente** clases Python → tablas PostgreSQL
- **Evita el SQL manual**: no necesitas escribir consultas SQL para el trabajo habitual
- **Gestiona relaciones**: One2many, Many2one, Many2many
- **Valida datos**: aplica restricciones (*constraints*) y validaciones
- **Controla el acceso**: aplica los permisos definidos en el módulo (modelo `ir.access`) tanto a nivel de modelo como de registro

<figure markdown="span" align="center">
  ![Image title](./imgs/odoo/odoo_ORM.png){ width="75%"  }
  <figcaption>Diagrama del ORM de Odoo</figcaption>
</figure>

!!!example "Ejemplo conceptual"

    En lugar de escribir SQL...

    ```sql
    SELECT * FROM sale_order WHERE state = 'draft';
    ```

    ...con el ORM de Odoo escribes Python:

    ```python
    orders = self.env['sale.order'].search([('state', '=', 'draft')])
    ```

!!! tip "Ventajas del ORM"
    - Código más legible y mantenible
    - Prevención de inyección SQL
    - Gestión automática de transacciones
    - Caché de registros: evita repetir consultas
    - Aplica automáticamente los permisos del usuario

### 2. Modelo-Vista-Controlador (MVC)

Cada módulo de Odoo reparte su código siguiendo el patrón **MVC**. En Odoo el reparto es algo diferente al MVC "clásico": la lógica de negocio vive en los **modelos**, no en los controladores.

#### Modelo (Model)

- **Definición**: Clases Python que representan entidades de negocio
- **Ubicación**: Archivos `.py` en la carpeta `models/`
- **Responsabilidad**: Estructura de datos (campos) **y** lógica de negocio (métodos)
- **Persistencia**: El ORM los guarda automáticamente en PostgreSQL

**Ejemplo**: El modelo `sale.order` define qué es un pedido de venta, sus campos (cliente, líneas, total...) y sus métodos (`action_confirm()` para confirmar, `action_cancel()` para cancelar...).

#### Vista (View)

- **Definición**: Archivos XML que definen cómo se visualizan los datos
- **Ubicación**: Archivos `.xml` en la carpeta `views/`
- **Responsabilidad**: Presentación de la información al usuario
- **Tipos**: Formulario, lista, kanban, calendario, gráfico, pivote, búsqueda...

**Ejemplo**: La vista de formulario de `sale.order` define qué campos se muestran del pedido, en qué orden, agrupados cómo y con qué botones.

#### Controlador (Controller)

- **Definición**: Código Python que recibe las peticiones y decide qué hacer con ellas
- **Ubicación**: Carpeta `controllers/` (rutas web) y, en la práctica, los **métodos de los modelos** que se ejecutan al pulsar un botón
- **Responsabilidad**: Atender peticiones HTTP, coordinar el flujo, devolver respuestas
- **Tipos**:
    - **Controladores HTTP**: clases que heredan de `http.Controller` y definen rutas (`@http.route('/mi/ruta')`). Se usan para páginas web, APIs o integraciones.
    - **Acciones de botón**: un botón de una vista llama a un método del modelo (por ejemplo `action_confirm`). Odoo hace de controlador por nosotros.

!!! tip "En resumen"
    | MVC | En un módulo de Odoo |
    |-----|----------------------|
    | **Modelo** | `models/*.py` → datos + lógica |
    | **Vista** | `views/*.xml` → presentación |
    | **Controlador** | `controllers/*.py` → rutas HTTP (+ el propio framework al pulsar botones) |

### 3. Servidor HTTP, WSGI y Werkzeug

Cuando el navegador hace una petición a Odoo, esta atraviesa varias piezas:

```text
Navegador ──HTTP──► Servidor HTTP de Odoo ──WSGI──► Aplicación Odoo ──► Controlador / ORM
                    (integrado, basado en h11)       (usa Werkzeug para
                                                      peticiones, respuestas
                                                      y rutas)
```

- **WSGI** (*Web Server Gateway Interface*) es el estándar de Python que define cómo se comunica un servidor web con una aplicación web. Odoo es una **aplicación WSGI**.
- **Servidor HTTP**: Odoo trae su **propio servidor integrado** (en Odoo 20 está construido sobre la librería `h11`). Por eso basta con ejecutar `odoo` para tenerlo escuchando en el puerto 8069; no necesitamos Apache, Gunicorn ni uWSGI.
- **Werkzeug** es una biblioteca de utilidades WSGI que Odoo utiliza para:
    - Representar las peticiones y respuestas HTTP
    - Enrutar cada URL al controlador correcto
    - Gestionar errores HTTP (404, 403...)

!!! info "¿Y en producción?"
    En producción se suele poner delante un **proxy inverso** (Nginx, Traefik...) que gestiona HTTPS y reenvía las peticiones al servidor de Odoo. Odoo sigue siendo quien atiende las peticiones.

### 4. Business Objects

Los **Business Objects** son los modelos que contienen tanto datos como lógica de negocio.

**Características**:

- Heredan de `models.Model`
- Combinan estructura (campos) y comportamiento (métodos)
- Representan entidades del mundo real (clientes, productos, facturas)
- Encapsulan la lógica relacionada con esa entidad

!!!example "Ejemplo conceptual"
    ```python
    from odoo import models, fields

    class Socio(models.Model):
        _name = 'biblioteca.socio'
        _description = 'Socio de la biblioteca'

        # DATOS (Estructura)
        name = fields.Char('Nombre')
        email = fields.Char('Email')

        # LÓGICA (Comportamiento)
        def enviar_bienvenida(self):
            # Lógica para enviar email de bienvenida
            pass
    ```

### 5. Wizards (Asistentes)

Los **Wizards** son formularios temporales, normalmente en una ventana emergente, que piden datos al usuario para realizar una operación (por ejemplo, "Facturar pedidos seleccionados" o "Importar datos").

- Heredan de `models.TransientModel`
- Sus registros son temporales: Odoo los borra automáticamente pasado un tiempo

Los veremos en detalle más adelante.

### 6. Cliente Web (OWL + Widgets)

El **cliente web** de Odoo es una aplicación JavaScript que se ejecuta en el navegador:

- **OWL** (Odoo Web Library)

    - Framework JavaScript propio de Odoo (similar a React o Vue)
    - Basado en componentes
    - Reactivo: la interfaz se actualiza sola cuando cambian los datos
    - Usa plantillas QWeb

- **Widgets**

Los **widgets** son los componentes visuales con los que se muestra y edita cada campo. Cada tipo de campo tiene un widget por defecto, y en la vista podemos elegir otro con el atributo `widget`:

| Tipo de Campo | Widget por defecto | Alternativas habituales |
|---------------|--------------------|-------------------------|
| `Char` | `char` | `email`, `phone`, `url` |
| `Boolean` | `boolean` (casilla) | `boolean_toggle` (interruptor) |
| `Date` / `Datetime` | `date` / `datetime` (selector de fecha) | — |
| `Selection` | `selection` (desplegable) | `radio`, `statusbar`, `priority` |
| `Many2one` | `many2one` (autocompletado con búsqueda) | `many2one_avatar` |
| `Many2many` | `many2many` (lista) | `many2many_tags` (etiquetas) |
| `Image` | `image` | — |
| `Html` | `html` (editor de texto enriquecido) | — |

```xml
<field name="activo" widget="boolean_toggle"/>
```

!!! info "Personalización"
    Puedes crear **widgets personalizados** con OWL para comportamientos específicos de tu negocio.

### Resumen de Componentes

| Componente | Descripción | Tecnología |
|------------|-------------|------------|
| **Base de Datos** | Almacenamiento persistente de datos | PostgreSQL |
| **ORM** | Mapeo objeto-relacional, abstrae SQL | Python |
| **Business Objects** | Modelos con datos + lógica de negocio | Python (`models.Model`) |
| **Servidor HTTP** | Atiende peticiones, enrutamiento | Python (servidor propio + Werkzeug, WSGI) |
| **Wizards** | Asistentes temporales | Python (`models.TransientModel`) |
| **Cliente Web** | Interfaz de usuario interactiva | JavaScript (OWL) + QWeb |
| **Widgets** | Componentes visuales de cada campo | JavaScript (OWL) |

## La Base de Datos en Odoo

### Diseño Automático

En Odoo **no se diseña la base de datos a mano**. En su lugar:

- El desarrollador **define clases Python** (modelos)
- El **ORM crea y modifica** automáticamente las tablas al instalar o actualizar el módulo
- **PostgreSQL** almacena los datos resultantes

!!! warning "Sin diagramas ER"
    Odoo no proporciona diagramas Entidad-Relación tradicionales. La "base de datos" es el resultado del mapeo automático de los modelos.

### Nomenclatura de Tablas y Campos

**Clases Python → Tablas PostgreSQL**

```python
# Clase Python en Odoo
class SaleOrder(models.Model):
    _name = 'sale.order'  # Nombre del modelo
```

Se mapea a:

```sql
-- Tabla en PostgreSQL
CREATE TABLE sale_order (...);
```

**Regla**: Los puntos (`.`) del `_name` se convierten en guiones bajos (`_`).

**Atributos Python → Columnas PostgreSQL**

```python
class SaleOrder(models.Model):
    _name = 'sale.order'

    date_order = fields.Datetime('Fecha Pedido')
    amount_total = fields.Monetary('Total')
    peso = fields.Float('Peso')
    partner_id = fields.Many2one('res.partner', 'Cliente')
```

Se mapea a:

```sql
CREATE TABLE sale_order (
    id SERIAL PRIMARY KEY,           -- creado automáticamente
    date_order TIMESTAMP,
    amount_total NUMERIC,
    peso DOUBLE PRECISION,
    partner_id INTEGER REFERENCES res_partner(id),
    create_uid INTEGER, create_date TIMESTAMP,   -- automáticos
    write_uid INTEGER,  write_date TIMESTAMP,    -- automáticos
    ...
);
```

**Reglas**:

- El nombre del atributo Python se usa tal cual como nombre de columna.
- El ORM añade siempre `id`, `create_uid`, `create_date`, `write_uid` y `write_date` (quién y cuándo creó o modificó cada registro).
- Un campo `Many2one` es una columna con una clave ajena (por convención su nombre acaba en `_id`).
- Un campo `One2many` **no crea columna**: es la "vista inversa" de un `Many2one` del otro modelo.
- Un campo `Many2many` **crea una tabla intermedia** que relaciona ambos modelos.

#### Ejemplos de Nomenclatura

| Modelo Python | Tabla PostgreSQL | Descripción |
|---------------|------------------|-------------|
| `res.partner` | `res_partner` | Contactos (clientes/proveedores) |
| `sale.order` | `sale_order` | Pedidos de venta |
| `sale.order.line` | `sale_order_line` | Líneas de pedido |
| `account.move` | `account_move` | Asientos contables / facturas |
| `product.product` | `product_product` | Productos |

### Inspección desde la Interfaz Web

Odoo permite **descubrir el nombre técnico** de modelos y campos desde la interfaz:

1. **Activar Modo Desarrollador**:

    - Ajustes → Activar el modo desarrollador
    - O añadir `?debug=1` a la URL

2. **Ver información técnica**:

    - Al pasar el ratón sobre un campo, aparece su nombre técnico y su modelo
    - El menú de depuración (icono del insecto) → **Ver metadatos** muestra el modelo y el identificador del registro
    - El mismo menú → **Editar vista** muestra el XML de la vista actual

!!! tip "Ejemplo práctico"
    Si en un formulario de contacto ves el campo "Nombre" y activas el modo desarrollador, verás que:

    - Modelo: `res.partner`
    - Campo: `name`
    - Tabla: `res_partner`
    - Columna: `name`

## Anatomía de un Módulo

Todo lo que programamos en Odoo se organiza en **módulos** (también llamados *addons*). Un módulo es una carpeta con una estructura conocida que Odoo sabe leer. Este es el "mapa" de un módulo completo:

```text
mi_modulo/
├── __init__.py            # Paquete Python: importa models/ y controllers/
├── __manifest__.py        # Ficha técnica: nombre, dependencias, ficheros a cargar
├── models/                # MODELO: clases Python (datos + lógica)
│   ├── __init__.py
│   └── mi_modelo.py
├── views/                 # VISTA: formularios, listas, menús y acciones (XML)
│   └── mi_modelo_views.xml
├── security/              # Permisos de acceso
│   └── ir.access.csv
├── controllers/           # CONTROLADOR: rutas web (opcional)
│   ├── __init__.py
│   └── main.py
├── data/                  # Datos que se cargan al instalar (opcional)
├── demo/                  # Datos de demostración (opcional)
└── static/                # Icono, imágenes, CSS y JS (opcional)
    └── description/
        └── icon.png
```

| Pieza | Para qué sirve |
|-------|----------------|
| `__init__.py` | Convierte la carpeta en un paquete Python e importa el código del módulo |
| `__manifest__.py` | Describe el módulo: nombre, versión, dependencias (`depends`) y ficheros XML/CSV que debe cargar (`data`) |
| `models/` | Define los modelos: cada clase será una tabla en la base de datos |
| `views/` | Define cómo se ven los datos y cómo se llega a ellos (menús y acciones) |
| `security/ir.access.csv` | Indica qué grupos de usuarios pueden leer, crear, modificar o borrar cada modelo. **Sin este fichero nadie puede acceder a los datos del módulo** |
| `controllers/` | Rutas web propias (páginas, APIs) |
| `data/`, `demo/`, `static/` | Datos iniciales, datos de ejemplo y recursos web |

!!! warning "Novedad de Odoo 20: `ir.access.csv`"
    Hasta Odoo 19 los permisos se definían en `security/ir.model.access.csv` (permisos por modelo) y en reglas `ir.rule` en XML (permisos por registro). En **Odoo 20 ambos se unifican** en un único modelo, `ir.access`, y un único fichero `security/ir.access.csv`. Si encuentras tutoriales con `ir.model.access.csv`, son de versiones anteriores.

### Ciclo de vida de un módulo

```text
 Crear/copiar carpeta  ──►  Actualizar lista   ──►  Instalar  ──►  Modificar código  ──►  Actualizar módulo
 en el addons_path          de aplicaciones         (crea tablas,                          (aplica cambios de
                                                     carga XML/CSV)                         modelos, vistas, permisos)
```

- **Instalar**: Odoo lee el manifest, crea las tablas de los modelos y carga los ficheros de `data`.
- **Actualizar**: vuelve a leer el módulo y aplica los cambios (nuevos campos, vistas, permisos...).
- **Desinstalar**: elimina las tablas y los datos del módulo.

!!! tip "Paso a paso en el siguiente apartado"
    No hace falta memorizar este mapa. En el apartado [Primer Módulo](05_04_primer_modulo.md) lo construiremos poco a poco con tres versiones de un "Hola Mundo":

    - **V1**: solo `__init__.py` y `__manifest__.py` → el mínimo para que Odoo reconozca un módulo
    - **V2**: añadimos `models/`, `views/` y `security/` → un módulo con datos e interfaz
    - **V3**: generamos toda la estructura automáticamente con `scaffold`

## Dónde está cada cosa en nuestro entorno

En nuestro entorno Docker (ver [Instalación de Odoo](05_02_instalacion_odoo.md)) las piezas de Odoo están repartidas así:

| Qué | Ruta dentro del contenedor | Dónde está en nuestro equipo |
|-----|----------------------------|------------------------------|
| Código de Odoo (núcleo + módulos oficiales) | `/usr/lib/python3/dist-packages/odoo/` | Dentro de la imagen `odoo:20` |
| Nuestros módulos | `/mnt/extra-addons` | `./data/addons` (bind mount) |
| Configuración | `/etc/odoo/odoo.conf` | `./data/odoo_config/odoo.conf` (bind mount) |
| Ficheros de Odoo (*filestore*, sesiones) | `/var/lib/odoo` | Volumen `odoo-data` |
| Base de datos | `/var/lib/postgresql/data` (contenedor PostgreSQL) | Volumen `db-data` |

### El código de Odoo

Si exploras `/usr/lib/python3/dist-packages/odoo/` dentro del contenedor (`docker exec -it odoo_dev_dam bash`) verás, entre otras, estas carpetas:

```text
odoo/
├── addons/      # Módulos oficiales: base, web, sale, account, crm, stock...
├── orm/         # El ORM: modelos (models.py), campos (fields_*.py), dominios...
├── http/        # Servidor HTTP, rutas y controladores web
├── api/         # Decoradores del ORM (@api.depends, @api.constrains...)
├── tools/       # Utilidades (configuración, fechas, traducciones...)
├── cli/         # Comandos de línea: server, shell, scaffold...
└── modules/     # Carga, instalación y actualización de módulos
```

- **`addons/`**: cada módulo oficial en su propia carpeta, con la misma estructura que acabamos de ver. Son el **mejor ejemplo** para aprender: si quieres saber cómo se hace algo, busca cómo lo hace un módulo oficial.
- **`orm/`, `http/`, `api/`...**: el núcleo del framework. Los desarrolladores **nunca lo modificamos**; lo usamos importándolo (`from odoo import models, fields, api`).

!!! warning "Nunca modifiques el código de Odoo"
    Para cambiar el comportamiento de un módulo oficial se crea **un módulo propio que lo hereda**. Así nuestros cambios sobreviven a las actualizaciones de Odoo. Lo veremos en el tema de herencia.

### Nuestros módulos: `addons_path`

Odoo busca módulos en las carpetas indicadas en el parámetro `addons_path` del fichero `odoo.conf`. En nuestro entorno:

```ini
addons_path = /mnt/extra-addons
```

Los módulos oficiales se añaden automáticamente, así que solo indicamos la carpeta de nuestros módulos. Mantenerlos **separados** de los oficiales es una buena práctica: facilita las actualizaciones de Odoo y las copias de seguridad de nuestro código.

## Recursos y Referencias

Documentación oficial (Odoo 20):

- [Odoo Developer Documentation](https://www.odoo.com/documentation/20.0/developer.html)
- [Tutorial oficial: Server Framework 101](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101.html)
- [ORM API Reference](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html)
- [Module Manifest Reference](https://www.odoo.com/documentation/20.0/developer/reference/backend/module.html)
- [Security in Odoo (`ir.access`)](https://www.odoo.com/documentation/20.0/developer/reference/backend/security.html)
- [View Architectures](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html)
- [Web Controllers](https://www.odoo.com/documentation/20.0/developer/reference/backend/http.html)
- [Changelog del ORM (cambios entre versiones)](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm/changelog.html)
- [Código fuente de Odoo 20 en GitHub](https://github.com/odoo/odoo/tree/20.0)

Tutoriales, guías y otros recursos:

- [What are ORM Methods in Odoo 18 (Cybrosys)](https://www.cybrosys.com/blog/what-are-orm-methods-in-odoo-18): repaso de `create`, `search`, `write`, `unlink`... Es de Odoo 18, pero estos métodos siguen igual en Odoo 20.
- [OWL - Odoo Web Library (GitHub)](https://github.com/odoo/owl): framework del cliente web
- [PEP 3333 - Especificación WSGI](https://peps.python.org/pep-3333/)
- [Documentación de Werkzeug](https://werkzeug.palletsprojects.com/)
- [Guías de la OCA (Odoo Community Association)](https://github.com/OCA/odoo-community.org/blob/master/website/Contribution/CONTRIBUTING.rst): convenciones de la comunidad para escribir módulos. Algunos ejemplos son de versiones antiguas, pero las normas de estilo siguen siendo una buena referencia.
