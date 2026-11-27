---
title: Creación de un modelo básico, vistas, menús y acciones
description: Ejemplo guiado de desarrollo de un módulo de gestión de tareas en Odoo 20
---

# Creación de un Modelo Básico

## Introducción

En esta sección vamos a realizar de forma guiada un ejemplo de desarrollo de un módulo que nos permitirá gestionar la realización de proyectos de desarrollo informático.

Básicamente, los elementos que vamos a tener en cuenta para nuestro módulo son los siguientes:

- **Proyectos**: Cada desarrollo de una aplicación diferente será un proyecto
- **Tareas**: El desarrollo se basa en la realización de tareas
- **Sprints**: Dividimos la fase de desarrollo en sprints temporales que agrupan una serie de tareas a realizar
- **Desarrolladores**: Son las personas que realizan cada una de las tareas del proyecto

En esta primera sesión nos centraremos solo en las **tareas**: crearemos el modelo, lo comprobaremos en la base de datos y lo haremos accesible desde un menú de Odoo.

!!! info "Cómo leer estos apuntes"
    Cada apartado tiene una parte **núcleo**, que es la que hacemos en clase, y bloques de **ampliación**, marcados como desplegables, que puedes repasar en casa o si vas adelantado. Si te saltas una ampliación, podrás seguir sin problema con el siguiente apartado.

### Convención de nombres

Antes de escribir una sola línea vamos a fijar cómo vamos a nombrar las cosas. Seguiremos la misma convención que usan los módulos oficiales de Odoo, de forma que lo que aprendas aquí te sirva para leer el código de cualquier módulo:

| Elemento | Convención | Ejemplo |
|---|---|---|
| Módulo (carpeta) | `snake_case`, con tu nombre | `tasks_sergio` |
| Clase Python | `CamelCase`, en singular | `Task` |
| Nombre del modelo (`_name`) | `modulo.modelo`, en singular | `tasks_sergio.task` |
| Campo principal | `name` | `name` |
| Campos | `snake_case`, en inglés | `description`, `start_date` |
| Relación a un registro (Many2one) | terminado en `_id` | `project_id` |
| Relación a varios registros (One2many, Many2many) | terminado en `_ids` | `task_ids` |
| Ids de XML | `modelo_view_tipo`, `modelo_action`... | `task_view_list`, `task_action` |
| Lo que ve el usuario (`string`, menús) | En castellano | `string="Descripción"` |

!!! tip "¿Por qué en inglés?"
    Todo el núcleo de Odoo está en inglés: `name`, `state`, `user_id`, `partner_id`... Cuando más adelante heredemos modelos de Odoo, si nuestros campos están en castellano acabaremos con cosas como `nombre` y `name` en el mismo modelo. Lo que ve el usuario final sí lo escribimos en castellano mediante el atributo `string`.

## Creación de la Aplicación

Para comenzar, puesto que ya tenemos el sistema configurado, procedemos a la creación de la estructura de la aplicación mediante **scaffold**, tal y como hicimos en el apartado "Mi primer módulo".

Debemos tener claro el nombre de nuestra aplicación, que será **tasks_sergio** en mi caso. Recuerda escribirlo ya en minúsculas y con guiones bajos: si escribes mayúsculas, `scaffold` las convierte y el nombre de la carpeta no será el que esperas.

!!!example "Creación de estructura mediante `scaffold` para nuestro nuevo módulo"
    ```bash
    docker compose exec --user "$(id -u):$(id -g)" odoo_sergio odoo scaffold tasks_sergio /mnt/extra-addons
    ```

    Gracias a `--user "$(id -u):$(id -g)"` los ficheros se crean con tu usuario como propietario y podrás editarlos directamente desde VSCode. En Windows con Docker Desktop no hace falta: quita esa opción.

Comprobamos que se ha generado toda la estructura:

!!! danger "📸 CAPTURA PENDIENTE DE REHACER (Odoo 20)"
    Debe mostrar la carpeta `tasks_sergio` recién creada con su estructura (`controllers`, `demo`, `models`, `security`, `views`, `__init__.py`, `__manifest__.py`).

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/01_Creación.png){ width="75%" }
  <figcaption>Creación de la estructura del módulo</figcaption>
</figure>

### Configurar el Manifest

Ahora configuramos el `__manifest__.py` para dar una descripción a nuestra aplicación. Fíjate en tres detalles:

- `'application': True` hace que nuestro módulo aparezca como aplicación en el panel principal y en el filtro "Aplicaciones".
- La línea de seguridad apunta a `security/ir.access.csv`, que crearemos más adelante en este mismo apartado. De momento la dejamos **comentada**.
- Quitamos de `data` el fichero `views/templates.xml` y la sección `demo`, que de momento no vamos a usar.

??? note "`__manifest__.py`"
    ```python
    {
        'name': "Tareas Sergio",
        'summary': "Gestión de tareas de proyectos de desarrollo",
        'description': """
    Gestión de proyectos de desarrollo: proyectos, sprints, tareas y desarrolladores.
        """,
        'author': "Sergio",
        'website': "https://www.ejemplo.com",
        'category': 'Productivity',
        'version': '0.1',
        'license': 'LGPL-3',
        'application': True,

        'depends': ['base'],

        'data': [
            # 'security/ir.access.csv',
            'views/views.xml',
        ],
    }
    ```

A continuación, **instalamos** el módulo para comprobar que todo funciona: **Aplicaciones → Actualizar lista de aplicaciones**, buscamos "Tareas Sergio" y pulsamos **Activar**.

!!! danger "📸 CAPTURA PENDIENTE DE REHACER (Odoo 20)"
    Debe mostrar el módulo "Tareas Sergio" instalado en la lista de aplicaciones.

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/02_PrimeraInstalacion.png){ width="70%" }
  <figcaption>Comprobación de que la aplicación está instalada correctamente</figcaption>
</figure>

??? tip "Ampliación: añadir un logo a tu módulo"
    Estaría bien crear un logotipo para nuestra aplicación y así identificarla rápidamente:

    1. Crea la carpeta `static/description/` dentro de tu módulo (`data/addons/tasks_sergio/static/description/`). Como es una carpeta compartida con el contenedor, puedes hacerlo desde VSCode o desde el explorador de archivos.
    2. Coloca dentro una imagen PNG cuadrada llamada exactamente `icon.png`.
    3. Recarga la página de Aplicaciones.

    Odoo lee el icono cada vez que muestra el módulo, así que no hace falta reinstalar nada. Si cambias la imagen y sigues viendo la anterior, es la caché del navegador: recarga con ++ctrl+shift+r++.

### ¿Qué hacer después de cada cambio?

Esta es una de las dudas más habituales al desarrollar en Odoo. Nuestro servidor arranca con `--dev=all`, que vigila los ficheros del módulo, y eso simplifica mucho las cosas:

| Lo que has cambiado | Qué hacer |
|---|---|
| La lógica de un método Python (el código de dentro) | **Nada**: al guardar, el servidor se reinicia solo. Recarga la página |
| Una vista que **ya existía** (añadir un campo a la lista, por ejemplo) | **Nada**: recarga la página |
| Un **modelo o campo nuevo**, o los atributos de un campo | **Actualizar el módulo** |
| Un **registro XML nuevo** (vista, acción, menú), la **seguridad** o el **manifest** | **Actualizar el módulo** |

Para **actualizar el módulo**: **Aplicaciones**, busca tu módulo, abre el menú **⋮** de su tarjeta y pulsa **Actualizar**.

!!! warning "Reiniciar NO es actualizar"
    `docker compose restart odoo_sergio` reinicia el servidor, pero **no actualiza la base de datos**. Si has añadido un campo nuevo y solo reinicias, Odoo cargará el código Python con el campo nuevo, pero la tabla no tendrá esa columna, y al abrir la vista verás un error como este:

    ```
    psycopg2.errors.UndefinedColumn: column tasks_sergio_task.priority does not exist
    ```

    La solución es simplemente **actualizar el módulo**. Reiniciar solo hace falta cuando el servidor se queda colgado tras un error grave.

??? tip "Ampliación: actualizar desde el terminal"
    Si prefieres no salir del terminal, este comando hace lo mismo que el botón **Actualizar** (sustituye `nombre_bd` por el nombre de tu base de datos):

    ```bash
    docker exec odoo_sergio odoo -d nombre_bd -u tasks_sergio --stop-after-init --no-http
    ```

**Ve poco a poco**: tras cada modificación, actualiza y comprueba que todo funciona. **Si hacemos muchos cambios a la vez sin actualizar ni verificar, nos encontraremos con errores arrastrados que serán muy difíciles de solucionar.**

## Creación del Modelo de Tareas

Comenzaremos creando el modelo que contendrá la información de las **tareas** en las que se dividirá nuestro desarrollo.

### Añadir el Modelo

Lo primero de todo será ir al fichero `models/models.py` y modificar el fichero existente para crear el modelo según nuestras necesidades.

Recordad que tenemos por una parte `__init__.py`, donde se importan los modelos que hay en `./models`, y que aquí tenemos otro `models/__init__.py` que nos indica los ficheros de modelo concretos a importar, en este caso `models/models.py`.

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/03_ArquitecturaModelos.png){ width="60%" }
  <figcaption>Arquitectura de importación de modelos</figcaption>
</figure>

En principio, los campos que vamos a necesitar van a ser los siguientes:

- Nombre de la tarea, de tipo texto corto (`fields.Char()`)
- Descripción, de tipo texto largo (`fields.Text()`)

Así pues, comencemos modificando el modelo. Siguiendo la convención:

- La clase se llama `Task`, en `CamelCase` y en singular.
- En `_name` indicamos el nombre técnico del modelo: el nombre del módulo, un punto y el nombre del modelo, `tasks_sergio.task`. Este es el nombre que usaremos para referirnos al modelo desde cualquier sitio (vistas, acciones, seguridad...).
- El campo principal se llama `name`. Odoo lo usa automáticamente para mostrar el registro (en los títulos de los formularios, en los desplegables de relaciones...).
- Con `string` indicamos la etiqueta que verá el usuario.

??? note "models.py"
    ```python
    from odoo import models, fields


    class Task(models.Model):
        _name = 'tasks_sergio.task'
        _description = 'Tarea de un proyecto'

        name = fields.Char(string="Nombre")
        description = fields.Text(string="Descripción")
    ```

Intenta hacer esta parte sin mirar la solución.

Como hemos añadido un **modelo nuevo**, ahora hay que **actualizar el módulo**.

### Revisión de la Base de Datos

En Odoo, la estructura de las tablas creadas depende del modelo definido en el sistema. Odoo utiliza el **ORM** (Object-Relational Mapping) de Python para mapear clases a tablas en la base de datos PostgreSQL.

Así pues, una vez actualizado el módulo, si no hemos tenido ningún problema, podemos comprobar cómo ha trabajado este **ORM** y cómo se ha creado el modelo. Por tanto, debe haber cambios en la base de datos.

Vamos a revisar estos cambios y comprobar que todo cambio en el modelo repercute en un cambio en las tablas.

Para comprobar los cambios realizados en la base de datos, tenemos tres opciones:

- Desde el propio interfaz de Odoo en modo desarrollo
- Desde la línea de comandos usando el interfaz de PostgreSQL
- Desde una herramienta de administración de base de datos con interfaz gráfico como [DBeaver](https://dbeaver.io/)

#### Desde el Interfaz de Odoo

Para revisar los modelos desde el interfaz de Odoo, una vez en modo desarrollo, accedemos a **Ajustes → Técnico → Estructura de la base de datos → Modelos**:

!!! danger "📸 CAPTURA PENDIENTE DE REHACER (Odoo 20)"
    Debe mostrar el menú **Ajustes → Técnico → Estructura de la base de datos** en Odoo 20.

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/04_ModelosInterfazOdoo.png){ width="70%" }
  <figcaption>Revisión de base de datos desde Odoo</figcaption>
</figure>

Aquí podemos ver un listado de todos los modelos, tanto del propio sistema Odoo como de todas las aplicaciones que tenemos instaladas.

En Odoo, el nombre de la tabla que se crea en la base de datos se determina por el atributo `_name` del modelo:

- Si defines `_name = 'tasks_sergio.task'`, la tabla se llamará `tasks_sergio_task`
- Odoo reemplaza los puntos (`.`) por guiones bajos (`_`) para formar el nombre de la tabla

Si buscamos el modelo que hemos creado, `tasks_sergio.task`, hacemos clic sobre él y podemos ver sus características así como los campos que tiene:

!!! danger "📸 CAPTURA PENDIENTE DE REHACER (Odoo 20)"
    Debe mostrar la ficha del modelo `tasks_sergio.task` con sus campos (`name`, `description` y los automáticos).

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/05_ModelosInterfazOdoo2.png){ width="60%" }
  <figcaption>Revisión de base de datos desde Odoo - Campos del modelo</figcaption>
</figure>

Como se puede ver en la figura anterior, además de los dos campos que hemos creado para el modelo, Odoo crea automáticamente una serie de campos: `id`, `create_uid`, `create_date`, `write_uid` y `write_date`, que llevan el control de quién y cuándo creó o modificó por última vez cada registro, y `display_name`, que es el texto con el que se muestra el registro.

??? example "Ampliación: desde la línea de comandos (psql)"
    Como somos apasionados de los sistemas, nos gusta comprobar que todo funciona desde el terminal, por lo que podemos entrar en el interfaz de PostgreSQL y desde ahí revisar tanto la existencia de la tabla asociada al modelo como sus campos.

    Accedemos directamente al interfaz de comandos de PostgreSQL dentro del contenedor:

    ```bash
    docker exec -it postgres_sergio psql -U odoo
    ```

    Una vez en el interfaz, comprobamos las bases de datos existentes y cambiamos a la correspondiente:

    ```sql
    \l
    \c nombre_base_datos
    ```

    Buscamos la tabla con una de las siguientes opciones:

    ```sql
    \dt *sergio*
    ```

    o con SQL:

    ```sql
    SELECT * FROM pg_tables WHERE tablename LIKE '%sergio%';
    ```

    En el primer caso, el `*` (asterisco) sirve como comodín.

    Finalmente, listamos los campos de la tabla:

    ```sql
    \d tasks_sergio_task
    ```

    o con SQL:

    ```sql
    SELECT column_name, data_type
    FROM information_schema.columns
    WHERE table_name = 'tasks_sergio_task';
    ```

    Para salir del interfaz de PostgreSQL:

    ```sql
    \q
    ```

    !!! danger "📸 CAPTURA PENDIENTE DE REHACER (Odoo 20)"
        Debe mostrar la salida de `\d tasks_sergio_task` en psql.

    <figure markdown="span" align="center">
      ![Image title](./imgs/ejemploT/06_ModelosInterfazOdoo3.png){ width="90%" }
      <figcaption>Revisión de base de datos - Campos del modelo desde interfaz PostgreSQL</figcaption>
    </figure>

??? example "Ampliación: desde DBeaver"
    También podemos utilizar esta aplicación de gestión de base de datos para acceder y comprobar las tablas y campos de nuestro modelo.

    Para ello, tras instalar la aplicación, creamos una nueva conexión a la base de datos. Como hemos expuesto el puerto del contenedor en la definición del `docker-compose.yml` (solo para nuestro equipo, `127.0.0.1`), podemos acceder como si se tratara de una base de datos en local: servidor `localhost`, puerto `5432`, usuario `odoo` y contraseña `odoo`.

    Creamos y configuramos una conexión:

    <figure markdown="span" align="center">
      ![Image title](./imgs/ejemploT/07_dbeaver_Config.png){ width="75%" }
      <figcaption>Configuración de conexión en DBeaver</figcaption>
    </figure>

    Si todo funciona bien, podemos ver también la tabla y su estructura:

    !!! danger "📸 CAPTURA PENDIENTE DE REHACER (Odoo 20)"
        Debe mostrar la tabla `tasks_sergio_task` y sus columnas en DBeaver.

    <figure markdown="span" align="center">
      ![Image title](./imgs/ejemploT/08_dbeaver_Tabla.png){ width="80%" }
      <figcaption>Tabla y su estructura en DBeaver</figcaption>
    </figure>

## Vistas, Menú y Acciones

Ahora que ya tenemos el modelo definido y lo hemos revisado en la base de datos, es momento de continuar trabajando con nuestro módulo y hacer que sea visible desde el menú de Odoo.

Para ello, tal y como hemos visto en el ejemplo de "Hola Mundo V3", tenemos que:

1. Definir las vistas que queremos publicar
2. Crear una acción que abra esas vistas
3. Mostrar una opción en el menú que lance la acción

### Configurando Vistas

De momento, este modelo no es accesible desde ningún sitio: no tenemos ninguna vista ni ningún menú. Odoo es capaz de generar unas vistas básicas si no definimos ninguna, pero vamos a ver cómo definir las nuestras para poder personalizarlas.

Las vistas están en el directorio `views/`, en un documento XML.

En el fichero `views/views.xml` que ha generado `scaffold` tenemos varios bloques comentados:

- Uno de vista (`ir.ui.view`)
- Uno de acción de ventana (`ir.actions.act_window`)
- Uno de acción de servidor (`ir.actions.server`), que no vamos a usar y podemos borrar
- Uno de menús (`menuitem`)

Vamos a ir viéndolos poco a poco, porque se trata de ir definiendo cada uno de esos bloques.

!!! warning "Cuidado al descomentar"
    Al descomentar los bloques, borra solo las líneas que contienen exactamente `<!--` y `-->` alrededor de cada bloque. Si queda un comentario abierto o se cruzan dos, el XML será inválido y el módulo no se actualizará.

Realmente, un bloque `<record>` implica que va a ser un **registro en la base de datos**. Este registro necesita saber en qué modelo se va a guardar: en el primer caso, en el modelo `ir.ui.view` (en Odoo, las vistas también son modelos).

Así pues, comenzamos con el primer bloque y le ponemos un `id` único. Siguiendo la convención, `task_view_list`: es la vista de tipo **lista** (antes llamada *tree*) del modelo de tareas. No hace falta poner el nombre del módulo delante: Odoo lo añade automáticamente, y el identificador completo será `tasks_sergio.task_view_list`.

Establecemos un nombre (no es lo más importante, pero hay que establecerlo). Por convención, `tasks_sergio.task.list`.

Después establecemos el **modelo**, que debe coincidir con el `_name` que hemos establecido al definirlo: `tasks_sergio.task`. Esto es fundamental.

A continuación, añadimos el listado de campos que mostrará la vista. En este caso, solo tenemos dos campos creados: `name` y `description`. De nuevo, son los mismos que hemos establecido en el modelo.

!!! danger "📸 CAPTURA PENDIENTE DE REHACER (Odoo 20)"
    Debe mostrar el bloque de la vista lista `task_view_list` en VSCode.

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/09_DefiniendoVistas.png){ width="80%" }
  <figcaption>Definiendo la vista de un modelo</figcaption>
</figure>

Este XML indica que es una vista de tipo **list** y que mostrará los campos especificados del modelo. Estos campos deben existir en el fichero Python, como hemos visto antes.

??? note "Código de la vista"
    ```xml
    <!-- Vista de lista -->
    <record model="ir.ui.view" id="task_view_list">
      <field name="name">tasks_sergio.task.list</field>
      <field name="model">tasks_sergio.task</field>
      <field name="arch" type="xml">
        <list>
          <field name="name"/>
          <field name="description"/>
        </list>
      </field>
    </record>
    ```

!!! info "Revisando la vista definida"
    Como es un registro XML nuevo, **actualizamos el módulo**. Después podemos encontrar la vista en **Ajustes → Técnico → Interfaz de usuario → Vistas**, buscando `tasks_sergio`.

    !!! danger "📸 CAPTURA PENDIENTE DE REHACER (Odoo 20)"
        Debe mostrar el listado de vistas filtrado por `tasks_sergio`.

    <figure markdown="span" align="center">
      ![Image title](./imgs/ejemploT/10_ListadoDeVistas.png){ width="80%" }
      <figcaption>Listado de vistas disponibles</figcaption>
    </figure>

### Acciones

La vista aún es inaccesible porque no hay ningún menú que permita acceder a ella. Para relacionarlo y ver una lista de tareas, vamos a activar la acción correspondiente.

Una **acción** permite abrir, cuando se relacione con una opción de menú, la vista correspondiente. Será un registro del modelo de acciones de ventana (`ir.actions.act_window`).

Continuamos pues con el siguiente bloque de código, asignándole el `id` `task_action`. Le ponemos un nombre (que será el título que se vea en pantalla), indicamos el modelo sobre el que actúa (`res_model`) y el orden en el que queremos que se muestren las vistas: primero la **list** que acabamos de crear y después la **form**, que Odoo generará automáticamente porque no la hemos definido.

??? note "Código de la acción"
    ```xml
    <!-- Acción de ventana -->
    <record model="ir.actions.act_window" id="task_action">
      <field name="name">Tareas</field>
      <field name="res_model">tasks_sergio.task</field>
      <field name="view_mode">list,form</field>
    </record>
    ```

Una acción relaciona un menú o botón con algo que se desencadena en el cliente y se convierte en una petición al servidor. En este caso, la acción se transforma en una petición que demanda al servidor las vistas **list** y **form** del modelo de tareas, y el servidor devolverá la vista **list** que hemos creado y una vista **form** generada automáticamente.

### Menús

Para que esta acción se pueda lanzar, el usuario necesita una opción de menú.

Así que seguimos con el bloque de menús y vamos a crear una opción de menú principal, `Tareas Sergio`. De ella colgará un submenú llamado `Gestión`, y de este, otro llamado `Tareas`. La acción del menú `Tareas` será la que hemos definido antes, de forma que al pulsarlo se cargue la vista de tareas.

El atributo `action` del menú es el `id` del `ir.actions.act_window` que hemos definido anteriormente.

Por una parte tenemos el código:

??? note "Bloques de menú"
    ```xml
    <!-- Menú principal -->
    <menuitem name="Tareas Sergio" id="menu_root"/>

    <!-- Categorías del menú -->
    <menuitem name="Gestión" id="menu_management" parent="menu_root"/>

    <!-- Opciones que lanzan acciones -->
    <menuitem name="Tareas" id="menu_tasks" parent="menu_management"
              action="task_action"/>
    ```

!!! tip "El orden importa"
    Odoo lee el XML de arriba a abajo, y un elemento solo puede hacer referencia a otro que ya se haya cargado antes. Por eso el orden es: **vistas → acciones → menús**. Si pones el menú antes que la acción a la que apunta, la actualización fallará.

Y por otra, tenemos el esquema de cómo debe estar todo conectado:

!!! danger "📸 IMAGEN PENDIENTE DE REHACER (Odoo 20)"
    Diagrama a actualizar con los nuevos nombres: menú `menu_root` (Tareas Sergio) → `menu_management` (Gestión) → `menu_tasks` (Tareas) con `action="task_action"` → acción `task_action` con `res_model = tasks_sergio.task` → vista `task_view_list`.

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/11_ManuOrganizacion.png){ width="80%" }
  <figcaption>Estructura de la configuración del menú</figcaption>
</figure>

Ahora ya tenemos definido el menú, y antes de seguir conviene volver a **actualizar el módulo** para asegurarnos de que no tenemos ningún error y comprobar si sale o no el menú.

Si revisamos, sigue sin salir nuestra aplicación en el menú tras haberlo definido. Esto se debe a los permisos, que abordamos en el siguiente punto.

## Permisos

En Odoo, para que un usuario pueda **ver un menú** y **acceder a listas o formularios** de un modelo, debe tener **permisos** sobre ese modelo. Por defecto, un modelo nuevo no tiene ningún permiso, así que solo el superusuario interno de Odoo podría usarlo. Ni siquiera el usuario administrador lo verá.

Los permisos se definen en un fichero CSV, `security/ir.access.csv`. El nombre del fichero no es casual: Odoo deduce de él en qué modelo se guardan los registros, que en este caso es `ir.access`.

!!! warning "Novedad en Odoo 20"
    Hasta Odoo 19, los permisos se definían en `ir.model.access.csv` (permisos por modelo) y las reglas de registro en `ir.rule`. En Odoo 20 ambos se fusionan en un único modelo, `ir.access`.

    - Si encuentras tutoriales (o código generado por IA) con `ir.model.access.csv`, son de versiones anteriores. En Odoo 20 ese fichero provoca un error al instalar el módulo.
    - Ojo: `scaffold` todavía genera un `security/ir.model.access.csv`. **Bórralo** y crea en su lugar `security/ir.access.csv`.

Cada línea del fichero define un permiso:

!!! example "Ejemplo `security/ir.access.csv`"

    ```csv
    id,name,model_id,group_id/id,operation,domain
    access_task_user,tasks_sergio.task user,tasks_sergio.task,base.group_user,crud,
    ```

Los campos son:

| Campo | Significado |
|---|---|
| `id` | Identificador único de la línea. Por convención, `access_<modelo>_<grupo>` |
| `name` | Nombre descriptivo del permiso. Puede ser cualquiera |
| `model_id` | El modelo al que se aplica el permiso: directamente su `_name` (`tasks_sergio.task`) |
| `group_id/id` | El grupo de usuarios que recibe el permiso. `base.group_user` son los usuarios internos (todos los empleados) |
| `operation` | Las operaciones permitidas, con una letra por operación: **c**reate (crear), **r**ead (leer), **u**pdate (modificar) y **d**elete (borrar). `crud` son todas; `r` sería solo lectura |
| `domain` | Opcional. Permite limitar el permiso a algunos registros (por ejemplo, "solo mis tareas"). Lo veremos más adelante. Vacío significa todos los registros |

!!! danger "¡Nunca dejes el grupo vacío!"
    En versiones anteriores, un grupo vacío significaba "todos los usuarios". En Odoo 20 significa lo contrario: es una **restricción** que se aplica a todos. Si quieres dar permiso a todos los usuarios internos, usa siempre `base.group_user`.

¿Y por qué no veíamos el menú? Odoo solo muestra una opción de menú si el usuario puede **leer** el modelo de la acción a la que apunta. Sin permisos sobre `tasks_sergio.task`, el menú `Tareas` se oculta y, como `Gestión` y `Tareas Sergio` se quedan sin opciones visibles, también se ocultan.

### Activar los Permisos en el Manifest

Ahora descomentamos la línea de seguridad en `__manifest__.py`. Fíjate en que va **la primera**, antes de las vistas: por convención, primero se cargan los permisos, después las vistas y por último los menús.

```python
'data': [
    'security/ir.access.csv',
    'views/views.xml',
],
```

Como hemos cambiado el manifest y la seguridad, **actualizamos el módulo** y recargamos la página: ya aparece la opción de menú principal. Si la abrimos, tenemos `Gestión` y `Tareas`. Al pulsar en `Tareas` aparece la vista con los campos definidos. Si pulsamos en **Nuevo**, podemos crear tareas (con una vista formulario generada por defecto).

### Verificación Rápida

Si algo no aparece, comprueba lo siguiente:

1. Activa el **modo desarrollador**
2. Ve a **Ajustes → Técnico → Seguridad → Permisos de acceso** y busca tu modelo: debe aparecer la línea que has definido en el CSV
3. Comprueba que tu usuario pertenece al grupo indicado (los usuarios internos están en `base.group_user`)
4. Verifica que el menú tiene una acción válida y que la acción apunta al modelo correcto

O directamente, podemos ver que ya aparecen en el menú de la aplicación todos los elementos que hemos definido:

!!! danger "📸 CAPTURA PENDIENTE DE REHACER (Odoo 20)"
    Debe mostrar la aplicación funcionando: menú **Tareas Sergio → Gestión → Tareas** y la vista lista con alguna tarea creada.

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/12_ManuVista.png){ width="80%" }
  <figcaption>Vista de menú y aplicación funcionando</figcaption>
</figure>

En esta imagen estamos viendo la vista de tipo lista con los dos campos, y además se ha accedido al menú y se pueden ver los tres niveles que hemos definido: **Tareas Sergio → Gestión → Tareas**.

De esta manera, hemos visto cómo crear un módulo con funcionalidad básica: un modelo, vistas, permisos, opciones de menú y cómo relacionarlo todo.

??? note "Código completo de la sesión"

    **`models/models.py`**

    ```python
    from odoo import models, fields


    class Task(models.Model):
        _name = 'tasks_sergio.task'
        _description = 'Tarea de un proyecto'

        name = fields.Char(string="Nombre")
        description = fields.Text(string="Descripción")
    ```

    **`security/ir.access.csv`**

    ```csv
    id,name,model_id,group_id/id,operation,domain
    access_task_user,tasks_sergio.task user,tasks_sergio.task,base.group_user,crud,
    ```

    **`views/views.xml`**

    ```xml
    <odoo>
      <data>
        <!-- Vista de lista -->
        <record model="ir.ui.view" id="task_view_list">
          <field name="name">tasks_sergio.task.list</field>
          <field name="model">tasks_sergio.task</field>
          <field name="arch" type="xml">
            <list>
              <field name="name"/>
              <field name="description"/>
            </list>
          </field>
        </record>

        <!-- Acción de ventana -->
        <record model="ir.actions.act_window" id="task_action">
          <field name="name">Tareas</field>
          <field name="res_model">tasks_sergio.task</field>
          <field name="view_mode">list,form</field>
        </record>

        <!-- Menús -->
        <menuitem name="Tareas Sergio" id="menu_root"/>
        <menuitem name="Gestión" id="menu_management" parent="menu_root"/>
        <menuitem name="Tareas" id="menu_tasks" parent="menu_management"
                  action="task_action"/>
      </data>
    </odoo>
    ```

!!! tip "Que tu aplicación aparezca la primera"
    Al pulsar el botón de aplicaciones (o en la pantalla de inicio), Odoo ordena las aplicaciones por el campo **Secuencia** (`sequence`) de su menú principal: cuanto más bajo, antes aparece. Por defecto vale `10`, así que nuestra aplicación queda mezclada con las demás.

    Para que aparezca la primera, añadimos el atributo `sequence` con un valor bajo al menú principal en `views/views.xml`:

    ```xml
    <menuitem name="Tareas Sergio" id="menu_root" sequence="1"/>
    ```

    Después, **actualizamos el módulo** y recargamos la página.

    También puedes ver y cambiar este valor desde la interfaz, en modo desarrollador: **Ajustes → Técnico → Interfaz de usuario → Elementos del menú**, buscando "Tareas Sergio", y en su ficha, el campo **Secuencia**.

    Pero ojo: si solo lo cambias desde la interfaz, la próxima vez que actualices el módulo Odoo volverá a cargar el valor del XML y perderás el cambio. Por eso lo ponemos en el XML.

    Aquí tienes el bloque, ya indentado con 4 espacios para pegarlo dentro del tip:

    **¿Y en la pantalla de Aplicaciones?** El listado de **Aplicaciones** (`/odoo/apps`) no usa el menú, sino la clave `sequence` del `__manifest__.py`. Odoo muestra primero los módulos que son aplicación (`'application': True`) y, entre ellos, ordena por `sequence` de menor a mayor. Si no la indicamos, vale `100`, y por eso los módulos oficiales (Ventas, CRM...), que usan valores bajos, salen antes que el nuestro.

    ```python
    'application': True,
    'sequence': 1,
    ```

    Tras cambiar el manifest, pulsa **Aplicaciones → Actualizar lista de aplicaciones** para que Odoo vuelva a leerlo.

---


## 🧩 Tu Turno: Gestor de Cocina

Ahora que has visto cómo crear un módulo completo de gestión de tareas, es tu turno de aplicar estos mismos conceptos en un contexto diferente. Vamos a crear un **Gestor de Cocina** que seguirá la misma estructura técnica pero adaptada al mundo de la gastronomía.

### Objetivos y Contexto

Vas a desarrollar un sistema para gestionar la cocina de un restaurante: los platos de la carta, los menús del día o semanales, los ingredientes y los chefs.

En esta primera sesión crearás el módulo básico con el modelo **Plato**, con dos campos sencillos (nombre y descripción), siguiendo los mismos pasos que acabamos de ver con el modelo de Tareas.

**Especificaciones técnicas**:

- **Módulo**: `kitchen_tunombre`
- **Modelo**: Plato, con clase `Dish` y `_name` `kitchen_tunombre.dish`
- **Campos**: `name` (Char) y `description` (Text), con sus etiquetas en castellano
- **Menú**: Cocina → Carta → Platos

!!! note "¿Por qué «Carta» y no «Menú»?"
    Más adelante tendremos un modelo **Menú** (menú del día, menú degustación...). Para no confundirlo con los menús de navegación de Odoo, a la sección de navegación la llamamos **Carta**.

### Pasos a Realizar

1. **Crear el módulo con scaffold**
    ```bash
    docker compose exec --user "$(id -u):$(id -g)" odoo_tunombre odoo scaffold kitchen_tunombre /mnt/extra-addons
    ```

2. **Configurar el `__manifest__.py`**
    - Pon un nombre como "Cocina" y actualiza el resumen y la descripción
    - Añade `'license': 'LGPL-3'` y `'application': True`
    - Quita `views/templates.xml` y la sección `demo`
    - Deja la línea de seguridad comentada de momento
    - Instala el módulo para comprobar que todo funciona

3. **Crear el modelo `Dish` en `models/models.py`**
    - Nombre de la clase: `Dish`
    - `_name`: `'kitchen_tunombre.dish'`
    - `_description`: "Plato de la carta"
    - Campos: `name` y `description`, con `string` en castellano
    - Actualiza el módulo

4. **Verificar el modelo en la base de datos**
    - Desde Odoo: **Ajustes → Técnico → Estructura de la base de datos → Modelos**
    - Busca tu modelo y verifica los campos
    - Opcional: comprueba la tabla `kitchen_tunombre_dish` desde psql o DBeaver

5. **Configurar la vista en `views/views.xml`**
    - Descomenta y modifica el bloque de vista tipo `list`
    - Usa como `id` `dish_view_list`
    - Indica correctamente el `model`
    - Añade los campos `name` y `description`

6. **Configurar la acción**
    - Descomenta el bloque `ir.actions.act_window` con `id` `dish_action`
    - Ponle como nombre "Platos"
    - Indica el modelo correcto en `res_model`
    - `view_mode`: `list,form`
    - Borra el bloque de la acción de servidor

7. **Configurar los menús**
    - Menú principal: "Cocina" (`menu_root`)
    - Submenú: "Carta"
    - Opción: "Platos" (vinculada a `dish_action`)
    - Actualiza el módulo: ¿aparece el menú? ¿Por qué?

8. **Configurar permisos**
    - Borra `security/ir.model.access.csv`
    - Crea `security/ir.access.csv`:
    ```csv
    id,name,model_id,group_id/id,operation,domain
    access_dish_user,kitchen_tunombre.dish user,kitchen_tunombre.dish,base.group_user,crud,
    ```
    - Descomenta la línea de seguridad en el manifest (la primera de `data`)

9. **Actualizar y probar**
    - Actualiza el módulo
    - Verifica que aparece el menú
    - Crea algunos platos de prueba

### Verificaciones

Antes de dar por terminado el ejercicio, comprueba que:

- El módulo se instala y se actualiza sin errores
- Aparece el menú "Cocina" en el panel de aplicaciones
- Al entrar en "Carta → Platos" aparece la vista de lista vacía
- Puedes crear nuevos platos con el botón **Nuevo**
- El formulario muestra los campos Nombre y Descripción
- Puedes guardar platos y aparecen en la lista

### Resultado Esperado

Al finalizar esta sesión deberías tener:

- Un módulo de Odoo instalado y funcionando
- Un modelo `Dish` con dos campos básicos
- Una vista de lista mostrando los platos
- Una vista de formulario (generada automáticamente) para crear y editar platos
- Un menú de navegación de tres niveles
- Permisos configurados correctamente con `ir.access.csv`

!!!example "Datos de Prueba Sugeridos"

    Para probar tu módulo, crea al menos estos 3 platos:

    1. **Ensalada César**
        - Descripción: "Lechuga romana, pollo a la parrilla, queso parmesano y salsa césar"

    2. **Pizza Margarita**
        - Descripción: "Tomate, mozzarella, albahaca fresca y aceite de oliva"

    3. **Tiramisú**
        - Descripción: "Postre italiano con café, mascarpone y cacao"

!!!tip "Consejos"

    - Haz commits frecuentes en Git mientras desarrollas, con mensajes que expliquen lo que has hecho
    - Si algo no funciona, revisa los logs: `docker logs odoo_tunombre -f`
    - Recuerda: **reiniciar no es actualizar**. Si añades un campo, un modelo o un XML nuevo, actualiza el módulo
    - Guarda capturas de pantalla de tu progreso

!!!question "Preguntas para Reflexionar"

    Una vez terminado el ejercicio, reflexiona sobre:

    1. ¿Qué diferencias técnicas hay entre tu módulo de Cocina y el de Gestión de Tareas?
    2. ¿Por qué es importante la nomenclatura en `_name` del modelo? ¿Qué nombre tendrá la tabla en PostgreSQL?
    3. ¿Qué pasa si no hay ninguna línea en `ir.access.csv` para tu modelo? ¿Y si dejas vacío el grupo?
    4. ¿Cómo se relaciona el `id` de la acción con el atributo `action` del menú?

En la siguiente sesión añadiremos más campos al modelo de Platos (precio, tiempo de preparación, disponibilidad, etc.) y empezaremos a crear relaciones con otros modelos como Menús e Ingredientes.

## Enlaces de interés

- [Documentación oficial: Server framework 101 - Models and basic fields (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/03_basicmodel.html)
- [Documentación oficial: Security - A brief introduction (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/04_securityintro.html)
- [Documentación oficial: Actions, menus y vistas básicas (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/05_firstui.html)
- [Documentación oficial: Coding guidelines (convenciones de nombres)](https://www.odoo.com/documentation/20.0/contributing/development/coding_guidelines.html)
- [DBeaver](https://dbeaver.io/)
