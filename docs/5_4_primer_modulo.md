---
title: Primer Módulo en Odoo
description: Creación del primer módulo en Odoo 20 - Tres versiones del Hola Mundo
---

Una vez instalado Odoo y comprendida su arquitectura, el siguiente objetivo será desarrollar nuestro primer módulo: el típico "Hola Mundo".

Vamos a crear **tres versiones diferentes** del módulo, cada una más completa que la anterior, para ir profundizando progresivamente en los elementos básicos de un módulo en Odoo.

!!! info "Nombres de los módulos"
    El nombre de la carpeta es el **nombre técnico** del módulo. Por convención se escribe en minúsculas y con guiones bajos (*snake_case*): `hola_mundo_v1`, `ventas_extra`, `biblioteca`... Evita mayúsculas, espacios y guiones medios.

## Hola Mundo - Versión 1: Módulo Mínimo

Esta primera versión no tendrá ninguna utilidad más allá de comprobar que somos capaces de crear e instalar un módulo (aunque no haga nada).

El objetivo es aprender la estructura mínima necesaria para que Odoo reconozca algo como un módulo instalable.

El primer paso siempre será crear una carpeta en el directorio `addons/` con el nombre del módulo:

```bash
mkdir ./data/addons/hola_mundo_v1
```

Dentro de esta carpeta crearemos **solo dos archivos**: `__init__.py` y `__manifest__.py`

```
data/addons/hola_mundo_v1/
├── __init__.py
└── __manifest__.py
```

### Archivo `__init__.py`

Este archivo le indica a Python que esta carpeta es un paquete. En esta versión estará **vacío** porque no tenemos modelos ni controladores que cargar.

```python
# hola_mundo_v1/__init__.py
# Archivo vacío - solo indica que esto es un paquete Python
```

### Archivo `__manifest__.py`

Este archivo contiene la descripción del módulo. Es la **ficha técnica** que le indica a Odoo:

- Cómo se llama el módulo
- Qué hace
- Qué necesita para funcionar
- Qué archivos debe cargar

```python
# hola_mundo_v1/__manifest__.py

{
    'name': 'Hola Mundo V1',
    'version': '1.0',
    'summary': 'Módulo básico de ejemplo',
    'description': 'Este es un módulo de ejemplo que no hace nada, solo sirve como plantilla.',
    'author': 'Tu Nombre',
    'category': 'Tools',
    'license': 'LGPL-3',
    'depends': ['base'],
    'data': [],
    'installable': True,
    'application': False,
    'auto_install': False,
}
```

Explicación de los Campos del Manifest:

| Campo | Descripción |
|-------|-------------|
| `name` | Nombre del módulo tal como aparecerá en la interfaz |
| `version` | Versión del módulo, útil para actualizaciones |
| `summary` | Descripción corta que aparece en la lista de aplicaciones |
| `description` | Descripción larga y detallada del módulo |
| `author` | Quién lo ha creado |
| `category` | Categoría en Odoo ("Tools", "Sales", "Inventory", etc.) |
| `license` | Licencia del módulo. Si no la indicas, Odoo usa `LGPL-3` pero muestra un aviso en el log cada vez que arranca |
| `depends` | Lista de módulos necesarios (casi todos dependen de `base`) |
| `data` | Archivos XML/CSV a cargar (vistas, menús, datos, seguridad) |
| `demo` | Archivos que se cargan solo si la base de datos tiene datos de demostración |
| `installable` | Si es `True`, el módulo se puede instalar |
| `application` | Si es `True`, se muestra como aplicación en el panel principal |
| `auto_install` | Si es `True`, se instala automáticamente si sus dependencias están instaladas |

!!! info "Campos opcionales"
    Existen más campos opcionales (`website`, `images`, `assets`...), pero con estos tienes lo básico para que el módulo funcione correctamente.

!!! tip "Formato de la versión"
    En los módulos profesionales es habitual que la versión empiece por la de Odoo: `20.0.1.0.0` (versión de Odoo + versión del módulo). Para nuestros ejemplos basta con `1.0`.

### Proceso de Instalación

#### Paso 1: Reiniciar el Servidor

Para que el servidor reconozca el nuevo módulo:

```bash
docker compose restart odoo_dev_dam
```

O pulsa el botón que configuramos en VSCode con **Action Buttons** (ver más abajo).

!!! note "¿Siempre hay que reiniciar?"
    La primera vez sí: mientras `data/addons` estaba vacía, Odoo ignoró esa carpeta al arrancar (recuerda el aviso `invalid addons directory` del apartado de instalación). Una vez que la carpeta contiene algún módulo, para que Odoo descubra un módulo nuevo suele bastar con **Actualizar lista de aplicaciones** (Paso 4).

#### Paso 2: Ver los Logs

Es recomendable tener los logs visibles para detectar posibles errores:

```bash
docker logs odoo_dev_dam -f
```

#### Paso 3: Activar Modo Desarrollador

Hay varias formas de activar el modo desarrollador en Odoo:

**Opción A: Desde el menú de Ajustes**

Ve a **Ajustes** → **Activar el modo desarrollador**

<figure markdown="span" align="center">
  ![Image title](./imgs/desarrollo/Odoo_AjustesModoDesarrollador.png){ width="75%" }
  <figcaption>Activar modo desarrollador desde ajustes</figcaption>
</figure>

**Opción B: Usando la URL directamente**

Añade `?debug=1` al final de la URL:

```
http://localhost:8069/web?debug=1
```

<figure markdown="span" align="center">
  ![Image title](./imgs/desarrollo/OdooDebug_1.png){ width="75%" }
  <figcaption>Activar modo desarrollador desde la URL</figcaption>
</figure>

Variantes de la URL:

- `?debug=1` - Modo desarrollador normal
- `?debug=assets` - Ver archivos fuente sin comprimir (útil para frontend)
- `?debug=tests` - Para pruebas automatizadas

**Opción C: Extensión del navegador**

Puedes usar la extensión [Odoo Debug](https://addons.mozilla.org/es-ES/firefox/addon/odoo-debug/) para Firefox o Chrome, que activa el modo con un solo clic.

<figure markdown="span" align="center">
  ![Image title](./imgs/desarrollo/OdooDebug_AddOns.png){ width="75%" }
  <figcaption>Extensión para activar modo desarrollador</figcaption>
</figure>

Una vez en modo desarrollo, aparecerán nuevas opciones en la interfaz, como un menú con forma de insecto que permite acceder a funcionalidades de desarrollador.

<figure markdown="span" align="center">
  ![Image title](./imgs/desarrollo/OdooDebug_Menus.png){ width="75%" }
  <figcaption>Nuevas opciones disponibles en modo desarrollador</figcaption>
</figure>

#### Paso 4: Actualizar Lista de Aplicaciones

1. Ve a **Aplicaciones**
2. Pulsa el botón **Actualizar lista de aplicaciones**
3. Busca "Hola Mundo V1" en el buscador
4. Quita el filtro "Aplicaciones" si no aparece (porque `application: False`)
5. Haz clic en **Activar** (instalar)

<figure markdown="span" align="center">
  ![Image title](./imgs/desarrollo/OdooActivar_Modulo.png){ width="75%" }
  <figcaption>Módulo buscado y listo para instalar</figcaption>
</figure>

Si todo ha ido bien, el módulo se instalará correctamente. Como no tiene funcionalidad, no aparecerá en ningún menú, pero puedes verificar su instalación viendo la información del módulo.

<figure markdown="span" align="center">
  ![Image title](./imgs/desarrollo/OdooEstado_Modulo.png){ width="75%" }
  <figcaption>Información del módulo instalado</figcaption>
</figure>

!!! tip "Instalar y actualizar desde el terminal"
    Todo lo anterior también se puede hacer desde la línea de comandos, sin pasar por la interfaz. Sustituye `nombre_bd` por el nombre de tu base de datos:

    ```bash
    # Instalar un módulo (-i)
    docker exec odoo_dev_dam odoo -d nombre_bd -i hola_mundo_v1 --stop-after-init --no-http

    # Actualizar un módulo ya instalado (-u)
    docker exec odoo_dev_dam odoo -d nombre_bd -u hola_mundo_v1 --stop-after-init --no-http
    ```

    - `--stop-after-init`: el proceso termina al acabar la instalación o actualización.
    - `--no-http`: no intenta abrir el puerto 8069, que ya está usando el servidor en marcha.

    El servidor que está en marcha detecta el cambio automáticamente; basta con recargar la página del navegador.

!!! tip "Configuración de VSCode"

     Para no tener que estar reiniciando `docker` desde la línea de comandos, podemos añadir a `Visual Studio Code` una extensión como **VS Code Action Buttons**. Una vez instalada, vamos a la configuración de la extensión y completamos el `json` de configuración así:

     ```json
     "commands": [
     {
          "name": "$(triangle-right) Run Odoo",
          "color": "purple",
          "singleInstance": true,
          "command": "docker compose down && docker compose up -d && docker logs odoo_dev_dam -f"
     },
     {
          "name": "$(triangle-right) Rerun Odoo",
          "color": "purple",
          "singleInstance": true,
          "command": "docker compose restart odoo_dev_dam && docker logs odoo_dev_dam -f"
     }
     ],
     ```

     El primer comando elimina los contenedores y los vuelve a crear (Odoo y base de datos). Los datos se conservan porque están en los volúmenes. Puede solucionar algunos problemas.

     El segundo reinicia solo el contenedor de Odoo sin recrearlo. Es más rápido y recarga el código Python.

     Ninguno de los dos **actualiza** los módulos: si has añadido modelos, campos, vistas nuevas o permisos, tendrás que actualizar el módulo (desde **Aplicaciones** o desde el terminal con `-u`).

     Los comandos se pueden utilizar en una terminal si no queremos hacer los botones o estamos en un entorno sin interfaz gráfica.

### Resumen de Pasos

!!! note "Proceso estándar de instalación"
    Estos pasos se repetirán cada vez que añadas un módulo nuevo:

    1. Crear los archivos necesarios del módulo
    2. Reiniciar el servidor de Odoo (si es el primer módulo de la carpeta)
    3. Activar el modo desarrollador (si no está activo)
    4. Ir a **Aplicaciones** → **Actualizar lista de aplicaciones**
    5. Buscar e instalar el módulo
    6. Comprobar en los logs que no haya errores

---

## Hola Mundo - Versión 2: Módulo con Interfaz

La versión anterior fue muy básica pero útil para entender el proceso. Ahora vamos a crear una versión completa que:

- Aparezca en el menú de aplicaciones
- Tenga un modelo de datos
- Muestre vistas (lista y formulario)
- Tenga permisos de seguridad configurados

### Estructura del Módulo

```
data/addons/hola_mundo_v2/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   └── hola.py
├── views/
│   └── hola_view.xml
└── security/
    └── ir.access.csv
```

Como puedes ver, ahora incluimos:

- **models/**: Carpeta con la definición del modelo de datos
- **views/**: Carpeta con las vistas (interfaz de usuario)
- **security/**: Carpeta con los permisos de acceso

### Archivo `__init__.py` (raíz)

Ahora el archivo raíz debe importar la carpeta `models`:

```python
# hola_mundo_v2/__init__.py

from . import models
```

### Archivo `__manifest__.py`

El manifest ahora incluye dependencias y archivos a cargar:

```python
# hola_mundo_v2/__manifest__.py

{
    'name': 'Hola Mundo V2',
    'version': '2.0',
    'summary': 'Módulo de ejemplo Hola Mundo V2',
    'description': 'Este módulo muestra un mensaje básico en Odoo con interfaz completa.',
    'author': 'Tu Nombre',
    'category': 'Tools',
    'license': 'LGPL-3',
    'depends': ['base'],
    'data': [
        'security/ir.access.csv',
        'views/hola_view.xml',
    ],
    'installable': True,
    'application': True,
}
```

!!! warning "Orden de carga"
    Odoo carga los archivos de `data` **en el orden en que aparecen**, y cada archivo solo puede hacer referencia a registros que ya se hayan cargado antes (por ejemplo, un menú que usa una acción, o una vista que restringe un botón a un grupo de usuarios). Por convención, los archivos de seguridad (`security/`) se ponen **primero**, luego las vistas y por último los menús.

### Archivo `models/__init__.py`

Este archivo permite a Python reconocer `models` como un paquete e importa el archivo del modelo:

```python
# hola_mundo_v2/models/__init__.py

from . import hola
```

!!! note "Importación en cadena"
    Cuando en el `__init__.py` raíz escribimos `from . import models`, Python busca el archivo `models/__init__.py`. Dentro de ese archivo, la línea `from . import hola` le dice a Odoo que cargue el modelo definido en `models/hola.py`.

### Archivo `models/hola.py`

Aquí se define el modelo de datos, que representa una tabla en la base de datos:

```python
# hola_mundo_v2/models/hola.py

from odoo import models, fields

class HolaMundo(models.Model):
    _name = 'hola.mundo.v2'
    _description = 'Modelo Hola Mundo V2'

    mensaje = fields.Char(string='Mensaje', default='¡Hola Mundo V2 desde Odoo!')
```

Explicación del Modelo:

| Elemento | Descripción |
|----------|-------------|
| `_name` | Nombre técnico del modelo (obligatorio). Define el nombre de la tabla en PostgreSQL |
| `_description` | Descripción del modelo (recomendado; si falta, Odoo muestra un aviso en el log) |
| `mensaje` | Campo de tipo texto que se mostrará en las vistas |
| `default` | Valor por defecto del campo |

La tabla en PostgreSQL se llamará `hola_mundo_v2` (los puntos se convierten en guiones bajos).

### Archivo `views/hola_view.xml`

Este archivo define cómo se visualizan los datos y cómo se accede al módulo:

```xml
<!-- hola_mundo_v2/views/hola_view.xml -->

<odoo>
    <!-- Vista de Lista -->
    <record id="view_hola_mundo_v2_list" model="ir.ui.view">
        <field name="name">hola.mundo.v2.list</field>
        <field name="model">hola.mundo.v2</field>
        <field name="arch" type="xml">
            <list>
                <field name="mensaje"/>
            </list>
        </field>
    </record>

    <!-- Vista de Formulario -->
    <record id="view_hola_mundo_v2_form" model="ir.ui.view">
        <field name="name">hola.mundo.v2.form</field>
        <field name="model">hola.mundo.v2</field>
        <field name="arch" type="xml">
            <form>
                <sheet>
                    <field name="mensaje"/>
                </sheet>
            </form>
        </field>
    </record>

    <!-- Acción que conecta las vistas con el menú -->
    <record id="action_hola_mundo_v2" model="ir.actions.act_window">
        <field name="name">Hola Mundo V2</field>
        <field name="res_model">hola.mundo.v2</field>
        <field name="view_mode">list,form</field>
    </record>

    <!-- Menús -->
    <menuitem id="menu_hola_mundo_v2_root" name="Hola Mundo V2"/>
    <menuitem id="menu_hola_mundo_v2" name="Mensajes" parent="menu_hola_mundo_v2_root"/>
    <menuitem id="menu_hola_mundo_v2_items" name="Ver Mensajes" parent="menu_hola_mundo_v2" action="action_hola_mundo_v2"/>
</odoo>
```

!!! info "Tipo de vista"
    Odoo deduce el tipo de vista a partir de la etiqueta raíz del `arch` (`<list>`, `<form>`...), por eso no hace falta indicarlo. Si quieres hacerlo explícito, puedes añadir `<field name="type">list</field>`.

!!! note "Nota histórica: `tree` → `list`"
    Hasta Odoo 17 la vista de lista se llamaba `tree` (etiqueta `<tree>`). Si encuentras ejemplos con `<tree>` o `view_mode` = `tree,form`, son de versiones antiguas: en Odoo 20 debes usar `list`.

Estructura de las Vistas. El archivo XML define:

1. **Vista de lista**: Cómo se muestra la tabla con todos los registros
2. **Vista de formulario**: Cómo se muestra el detalle de un registro individual
3. **Acción**: Conecta el modelo con las vistas
4. **Menús**: Estructura de navegación para acceder al módulo

### Archivo `security/ir.access.csv`

Este archivo define quién puede acceder al modelo y qué puede hacer con él:

```csv
id,name,model_id,group_id/id,operation,domain
access_hola_mundo_v2,hola.mundo.v2,hola.mundo.v2,base.group_user,crud,
```

Descripción del fichero de permisos:

| Columna | Descripción |
|---------|-------------|
| `id` | Identificador único del permiso |
| `name` | Nombre descriptivo |
| `model_id` | Modelo al que se aplica, escrito con su `_name` (`hola.mundo.v2`) |
| `group_id/id` | Grupo de usuarios al que se concede el permiso. `base.group_user` = todos los usuarios internos |
| `operation` | Operaciones permitidas, como letras de `crud`: **c**reate (crear), **r**ead (leer), **u**pdate (modificar), **d**elete (borrar). Ejemplos: `crud` = todo, `r` = solo lectura, `cru` = todo menos borrar |
| `domain` | Opcional. Condición que deben cumplir los registros (lo veremos más adelante). Vacío = todos los registros |

!!! danger "Sin permisos, sin acceso"
    Si no incluyes este archivo, **ningún usuario podrá acceder al módulo**, aunque esté instalado. Odoo deniega el acceso por defecto por razones de seguridad.

!!! danger "No dejes `group_id` vacío"
    En Odoo 20, una línea **sin grupo** no da permiso a todo el mundo: es una **restricción** que se aplica a todos los usuarios. Si dejas el grupo vacío, el módulo se instala sin errores pero nadie puede ver los datos. Indica siempre un grupo, normalmente `base.group_user`.

!!! warning "Novedad de Odoo 20: adiós a `ir.model.access.csv`"
    Hasta Odoo 19 los permisos se definían en `security/ir.model.access.csv`, con otras columnas:

    ```csv
    id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
    access_hola_mundo_v2,hola.mundo.v2,model_hola_mundo_v2,base.group_user,1,1,1,1
    ```

    En Odoo 20 ese modelo ya no existe. Si cargas un fichero con ese nombre, la instalación falla con el error `KeyError: 'ir.model.access'`. Lo verás en muchos tutoriales de internet: recuerda que son de versiones anteriores.

### Instalación de la Versión 2

Sigue el mismo proceso que en la Versión 1:

1. Crea todos los archivos en las ubicaciones indicadas
2. Ve a **Aplicaciones** → **Actualizar lista de aplicaciones**
3. Busca **Hola Mundo V2**
4. Haz clic en **Activar** (instalar)

Esta vez, al instalar el módulo, aparecerá una nueva aplicación llamada "Hola Mundo V2", y podrás acceder a las vistas y crear registros.

!!! tip "Diferencia con la V1"
    Si buscas módulos sin quitar el filtro "Aplicaciones", solo verás la V2 porque en su manifest tiene `'application': True`. La V1 solo aparecerá si quitas ese filtro.

---

## Hola Mundo - Versión 3: Usando Scaffold

Un **scaffold** es una herramienta que genera automáticamente la estructura básica de un módulo. Es como un "esqueleto" inicial que incluye todos los archivos y carpetas necesarios para empezar a desarrollar.

En lugar de crear manualmente cada archivo y carpeta, Odoo puede hacerlo por nosotros con un solo comando.

### Crear el Módulo con Scaffold

Para crear un módulo con scaffold, ejecutamos:

```bash
docker compose exec --user "$(id -u):$(id -g)" odoo_dev_dam odoo scaffold hola_mundo_v3 /mnt/extra-addons
```

Este comando:

- Ejecuta `odoo scaffold` dentro del contenedor
- Crea un módulo llamado `hola_mundo_v3`
- Lo ubica en `/mnt/extra-addons` (que está mapeado a `./data/addons/`)
- Con `--user "$(id -u):$(id -g)"` los ficheros se crean con **tu usuario** como propietario, así podrás editarlos desde VSCode (en Windows con Docker Desktop no hace falta: quita esa opción)

!!! warning "Escribe el nombre en snake_case"
    El scaffold convierte el nombre que le des a minúsculas con guiones bajos, añadiendo un `_` delante de cada mayúscula. Si escribes `HolaMundo_V3` obtendrás la carpeta `hola_mundo__v3` (con dos guiones bajos). Escríbelo directamente como `hola_mundo_v3`.

<figure markdown="span" align="center">
  ![Image title](./imgs/desarrollo/Scaffold_HolaMundoV3.png){ width="75%" }
  <figcaption>Estructura creada por el comando scaffold</figcaption>
</figure>

!!! tip "No puedo editar los ficheros"
    Si creaste el módulo sin `--user`, los ficheros pertenecerán al usuario interno del contenedor. Recupera la propiedad desde tu equipo con:

    ```bash
    sudo chown -R $(id -u):$(id -g) data/addons/hola_mundo_v3
    ```

### Estructura Generada

Scaffold crea automáticamente:

```
hola_mundo_v3/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   └── models.py               # Modelo de ejemplo (comentado)
├── views/
│   ├── views.xml               # Vistas de ejemplo (comentadas)
│   └── templates.xml           # Templates web (comentadas)
├── controllers/
│   ├── __init__.py
│   └── controllers.py          # Controladores web (comentados)
├── security/
│   └── ir.model.access.csv     # ¡Formato antiguo! Lo cambiaremos
└── demo/
    └── demo.xml                # Datos de demostración (comentados)
```

**Instalación inicial**: En este estado, el módulo ya es instalable pero no hace nada (similar a la Versión 1):

1. Actualiza la lista de aplicaciones
2. Busca "hola_mundo_v3"
3. Instálalo

Para que el módulo funcione como la Versión 2, debes:

1. **Descomentar `models/models.py`**: Este archivo contiene un modelo de ejemplo. Descomenta el código y personalízalo:

    ```python
    # models/models.py
    from odoo import models, fields, api


    class HolaMundoV3(models.Model):
        _name = 'hola_mundo_v3.hola_mundo_v3'
        _description = 'Ejemplo con Scaffold'

        name = fields.Char()
        value = fields.Integer()
        value2 = fields.Float(compute="_value_pc", store=True)
        description = fields.Text()

        @api.depends('value')
        def _value_pc(self):
            for record in self:
                record.value2 = float(record.value) / 100
    ```

    El scaffold nombra el modelo como `<modulo>.<modulo>`. Puedes cambiarlo por un nombre más descriptivo, pero recuerda usar el mismo en las vistas y en la seguridad.

2. **Descomentar `views/views.xml`**: Contiene las vistas, la acción y los menús de ejemplo. Basta con quitar las líneas `<!--` y `-->` que rodean cada bloque:

    ```xml
    <!-- views/views.xml -->
    <odoo>
      <data>
        <!-- explicit list view definition -->
        <record model="ir.ui.view" id="hola_mundo_v3.list">
          <field name="name">hola_mundo_v3 list</field>
          <field name="model">hola_mundo_v3.hola_mundo_v3</field>
          <field name="arch" type="xml">
            <list>
              <field name="name"/>
              <field name="value"/>
              <field name="value2"/>
            </list>
          </field>
        </record>

        <!-- actions opening views on models -->
        <record model="ir.actions.act_window" id="hola_mundo_v3.action_window">
          <field name="name">hola_mundo_v3 window</field>
          <field name="res_model">hola_mundo_v3.hola_mundo_v3</field>
          <field name="view_mode">list,form</field>
        </record>

        <!-- Top menu item -->
        <menuitem name="hola_mundo_v3" id="hola_mundo_v3.menu_root"/>
        <!-- menu categories -->
        <menuitem name="Menu 1" id="hola_mundo_v3.menu_1" parent="hola_mundo_v3.menu_root"/>
        <!-- actions -->
        <menuitem name="List" id="hola_mundo_v3.menu_1_list" parent="hola_mundo_v3.menu_1"
                  action="hola_mundo_v3.action_window"/>
      </data>
    </odoo>
    ```

    El archivo generado incluye además una acción de servidor y un segundo menú de ejemplo; puedes dejarlos o borrarlos.

    !!! warning "Cuidado al descomentar XML"
        Los comentarios en línea como `<!-- explicit list view definition -->` hay que dejarlos tal cual: borra solo las líneas que contienen únicamente `<!--` o `-->`. Si borras uno de los extremos de un comentario de una línea, el XML queda mal formado y Odoo mostrará un error `XMLSyntaxError`.

3. **Sustituir el archivo de seguridad**: El scaffold de Odoo 20 todavía genera el fichero antiguo `ir.model.access.csv`, que **ya no funciona**. Bórralo y crea en su lugar `security/ir.access.csv`:

    ```csv
    id,name,model_id,group_id/id,operation,domain
    access_hola_mundo_v3,hola_mundo_v3.hola_mundo_v3,hola_mundo_v3.hola_mundo_v3,base.group_user,crud,
    ```

    !!! info "Las herramientas también se quedan desfasadas"
        Es un buen ejemplo de algo habitual en desarrollo: cuando cambia una versión, no todas las herramientas ni toda la documentación se actualizan a la vez. Ante un error, revisa siempre la documentación de **tu** versión.

4. **Revisar `__manifest__.py`**: Actualiza la información del módulo y deja en `data` los ficheros que vas a usar, con la seguridad apuntando al nuevo fichero:

    ```python
    # __manifest__.py
    {
        'name': "Hola Mundo V3",
        'summary': "Módulo creado con scaffold",
        'description': """
            Módulo de ejemplo creado automáticamente con scaffold
        """,
        'author': "Tu Nombre",
        'category': 'Tools',
        'version': '3.0',
        'license': 'LGPL-3',
        'depends': ['base'],
        'data': [
            'security/ir.access.csv',
            'views/views.xml',
            'views/templates.xml',
        ],
        'demo': [
            'demo/demo.xml',
        ],
        'application': True,
    }
    ```

5. **Controladores (opcional)**: El archivo `controllers/controllers.py` contiene ejemplos de controladores web. Puedes descomentarlo si quieres crear páginas web personalizadas.

### Actualizar el Módulo

Una vez descomentado el código, como hemos añadido un modelo, vistas y permisos nuevos, hay que **actualizar** el módulo:

1. Ve a **Aplicaciones**
2. Busca "hola_mundo_v3"
3. Haz clic en los tres puntos del módulo
4. Selecciona **Actualizar**

O desde el terminal:

```bash
docker exec odoo_dev_dam odoo -d nombre_bd -u hola_mundo_v3 --stop-after-init --no-http
```

Ahora el módulo tendrá funcionalidad completa con vistas, modelos y menús.

<figure markdown="span" align="center">
  ![Image title](./imgs/desarrollo/HolaMundoV3_funcionando.png){ width="75%" }
  <figcaption>Módulo Hola Mundo V3 funcionando con scaffold</figcaption>
</figure>

### Archivos Opcionales

- **`demo/demo.xml`**: Contiene datos de demostración que se cargan automáticamente si la base de datos se creó con datos de prueba. Es útil para desarrollo pero no se usa en producción.

- **`controllers/controllers.py`**: Permite crear rutas web personalizadas (páginas accesibles desde el navegador). No lo necesitamos para un módulo básico.

- **`views/templates.xml`**: Define templates QWeb para páginas web. Útil si quieres personalizar el frontend del módulo.

### Ventajas de Usar Scaffold

- Genera toda la estructura automáticamente
- Incluye ejemplos de código comentados
- Sigue las convenciones de nombres de Odoo
- Ahorra tiempo en la creación inicial
- Incluye archivos que podrías olvidar (como `__init__.py`)

También debemos tener en cuenta que hay ocasiones en que es aconsejable o no utilizar Scaffold:

**Usa scaffold cuando**:

- Empiezas un módulo nuevo desde cero
- Quieres asegurarte de tener la estructura correcta
- Necesitas ejemplos de código para guiarte

**Crea manualmente cuando**:

- Estás aprendiendo y quieres entender cada archivo
- Necesitas solo una parte específica
- Quieres un módulo muy simple sin archivos extra

---

## Resumen de las Tres Versiones

| Versión | Archivos | Funcionalidad | Objetivo de la implementación |
|---------|----------|---------------|---------------------|
| **V1** | `__init__.py`<br>`__manifest__.py` | Ninguna | Estructura mínima de un módulo |
| **V2** | V1 + models + views + security | Completa con interfaz | Módulo funcional completo |
| **V3** | Generado con scaffold | Similar a V2 | Uso de herramientas de Odoo |

## Recursos Adicionales

- [Documentación oficial: Scaffolding](https://www.odoo.com/documentation/20.0/developer/reference/cli.html#reference-cmdline-scaffold)
- [Documentación oficial: Module Manifest](https://www.odoo.com/documentation/20.0/developer/reference/backend/module.html)
- [Documentación oficial: Models (ORM)](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html)
- [Documentación oficial: Security (`ir.access`)](https://www.odoo.com/documentation/20.0/developer/reference/backend/security.html)
- [Tutorial oficial: Server Framework 101](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101.html) — el tutorial oficial de Odoo para aprender a crear módulos paso a paso
