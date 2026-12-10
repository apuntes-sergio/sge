---
title: Campos básicos y relacionales
description: Añadir campos básicos y crear relaciones entre modelos en Odoo 20
---

# Campos Básicos y Relacionales

Seguimos con el ejemplo creado en la sección anterior. En este apartado veremos cómo añadir distintos **campos básicos** y **relaciones** a nuestros modelos en Odoo. No nos centraremos en vistas avanzadas, sino en entender la relación entre modelos y cómo mostrar estos campos en vistas sencillas.

Partimos de un modelo `tasks_sergio.task` con dos campos: `name` y `description`.

!!! note "Documentación de desarrollo ORM"
    Puedes consultar la [referencia de campos del ORM de Odoo 20](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#reference-orm-fields) para más información sobre los campos disponibles y todos sus parámetros.

## Campos Básicos y Parámetros

### Tipos de Campos Básicos

Estos son los tipos de campo que más vamos a utilizar:

| Tipo | Para qué sirve | Ejemplo |
|---|---|---|
| `fields.Char` | Texto corto (una línea) | Nombre de una tarea |
| `fields.Text` | Texto largo (varias líneas) | Descripción |
| `fields.Html` | Texto con formato (negrita, listas...) | Notas con formato |
| `fields.Integer` | Número entero | Minutos de preparación |
| `fields.Float` | Número decimal | Horas estimadas, un precio sencillo |
| `fields.Monetary` | Importe en una moneda (necesita un campo de moneda) | Importe de una factura |
| `fields.Boolean` | Verdadero o falso (casilla) | ¿Está finalizada? |
| `fields.Date` | Fecha (sin hora) | Fecha de entrega |
| `fields.Datetime` | Fecha y hora | Inicio de una tarea |
| `fields.Selection` | Una opción de una lista fija | Prioridad: baja, media o alta |
| `fields.Image` | Imagen | Logo de una tecnología |

### Parámetros Comunes

Al crear un campo, puedes añadir parámetros que modifican su comportamiento:

- **string**: Etiqueta que se muestra en la interfaz. Si no se indica, Odoo la genera a partir del nombre del campo (`start_date` → "Start Date"), por eso siempre la indicamos en castellano
- **required**: Hace el campo obligatorio
- **readonly**: Hace el campo de solo lectura (no editable desde la interfaz)
- **help**: Mensaje de ayuda que aparece al pasar el cursor sobre la etiqueta del campo

Recuerda lo que vimos en el apartado anterior: al añadir campos nuevos al modelo hay que **actualizar el módulo** (Aplicaciones → ⋮ → **Actualizar**). Reiniciar no es suficiente.

### Ejemplo de Campos Básicos

Vamos a añadir los siguientes campos al modelo de tareas:

- `start_date`: fecha y hora de inicio que debe ser un campo obligatorio, tipo `Datetime`
- `end_date`: fecha y hora de fin, tipo `Datetime`
- `is_done`: si la tarea está finalizada, tipo `Boolean`
- `priority`: prioridad de la tarea, tipo `Selection`. El usuario debe elegir entre `Baja`, `Media` y `Baja`

Además, añadiremos parámetros a todos los campos (tanto a los nuevos como a los existentes) para mejorar la usabilidad.

!!! tip "¿Y la fecha de creación?"
    No hace falta crear un campo para la fecha de creación de la tarea: como vimos en el apartado anterior, Odoo ya añade automáticamente a todos los modelos los campos `create_date` (fecha de creación) y `write_date` (fecha de última modificación).

??? note "models.py"
    ```python
    from odoo import models, fields


    class Task(models.Model):
        _name = 'tasks_sergio.task'
        _description = 'Tarea de un proyecto'

        name = fields.Char(
            string="Nombre",
            required=True,
            help="Introduzca el nombre de la tarea")

        description = fields.Text(
            string="Descripción",
            help="Breve descripción de la tarea")

        start_date = fields.Datetime(
            string="Fecha de inicio",
            required=True,
            help="Fecha y hora de inicio de la tarea")

        end_date = fields.Datetime(
            string="Fecha de fin",
            help="Fecha y hora de finalización de la tarea")

        is_done = fields.Boolean(
            string="Finalizada",
            help="Indica si la tarea ha sido finalizada o no")

        priority = fields.Selection(
            selection=[
                ('low', 'Baja'),
                ('medium', 'Media'),
                ('high', 'Alta'),
            ],
            string="Prioridad",
            help="Prioridad de la tarea")
    ```

El campo **Selection** merece una explicación. Recibe una lista de opciones, y cada opción es una pareja `(valor, etiqueta)`:

- El **valor** (`'low'`, `'medium'`, `'high'`) es lo que se guarda en la base de datos y lo que usaremos en el código Python. Por eso lo escribimos en inglés y en minúsculas.
- La **etiqueta** (`'Baja'`, `'Media'`, `'Alta'`) es lo que ve el usuario en el desplegable.

Una vez añadidos, **actualizamos el módulo** y comprobamos que todo funciona bien:

1. Comprueba que aparecen los nuevos campos en el formulario
2. Verifica que sale la ayuda al pasar el cursor sobre la etiqueta
3. Comprueba que los campos obligatorios no te dejan guardar si están vacíos
4. Comprueba que la prioridad se muestra como un desplegable con las tres opciones

### Actualizando las Vistas

Si no definimos una vista de formulario, Odoo genera una automáticamente con todos los campos, pero suele ser muy básica y poco organizada.

Para personalizarla, vamos a editar el archivo `views/views.xml` y definir explícitamente qué campos queremos mostrar y cómo organizarlos.

**Estrategia**: copiar la vista `list` existente y adaptarla para crear una vista `form`:

- Cambiar el `id` (`task_view_form`) y el `name` (`tasks_sergio.task.form`)
- Cambiar `<list>` por `<form>`
- Añadir `<sheet>` (la "hoja" blanca del formulario) y `<group>` para organizar los campos con su etiqueta
- Seleccionar qué campos mostrar en cada vista

??? note "views/views.xml (vistas de tareas)"
    ```xml
    <!-- Vista de lista -->
    <record model="ir.ui.view" id="task_view_list">
      <field name="name">tasks_sergio.task.list</field>
      <field name="model">tasks_sergio.task</field>
      <field name="arch" type="xml">
        <list>
          <field name="name"/>
          <field name="priority"/>
          <field name="is_done"/>
        </list>
      </field>
    </record>

    <!-- Vista de formulario -->
    <record model="ir.ui.view" id="task_view_form">
      <field name="name">tasks_sergio.task.form</field>
      <field name="model">tasks_sergio.task</field>
      <field name="arch" type="xml">
        <form>
          <sheet>
            <group>
              <field name="name"/>
              <field name="description"/>
              <field name="priority"/>
              <field name="start_date"/>
              <field name="end_date"/>
              <field name="is_done"/>
            </group>
          </sheet>
        </form>
      </field>
    </record>
    ```

Observa que no todos los campos aparecen en todas las vistas. En este ejemplo:

- **Vista lista**: 3 campos (nombre, prioridad y finalizada)
- **Vista formulario**: todos los campos

!!! warning "Nombre del modelo"
    Es fundamental que el valor del campo `model` coincida exactamente con el `_name` del modelo Python. Si te equivocas, la actualización del módulo fallará.

Como hemos añadido una vista nueva (un registro XML nuevo), **actualizamos el módulo**. Comprueba que todo funciona correctamente y que puedes introducir valores en todos los campos.

## Relaciones Entre Modelos

Las relaciones entre modelos (y por tanto entre tablas de la base de datos) se simplifican mucho gracias al **ORM**. Odoo proporciona tres tipos de campos relacionales:

| Tipo | Uso | Ejemplo |
|------|-----|---------|
| **Many2one** | Muchos a uno | Muchas tareas → 1 sprint |
| **One2many** | Uno a muchos | 1 sprint → muchas tareas |
| **Many2many** | Muchos a muchos | Tareas ↔ Tecnologías |

!!! info "Gestión automática"
    El ORM se encarga de crear las claves foráneas y, en el caso de las relaciones **Many2many**, también la tabla intermedia. No tienes que escribir nada de SQL.

Recuerda la convención de nombres del apartado anterior: los campos **Many2one** terminan en `_id` y los **One2many** y **Many2many** en `_ids`. Así, solo con leer el nombre del campo, sabemos si contiene un registro o varios.

### Esquema de este apartado

Antes de programar, veamos qué parte del esquema entidad-relación del módulo vamos a construir hoy: **Tarea**, **Sprint** y **Tecnología**. Dentro de cada entidad aparecen los campos relacionales que crearemos, con su tipo:

```mermaid
erDiagram
    Sprint |o--o{ Tarea : "planifica"
    Tarea }o--o{ Tecnología : "usa"
    Sprint {
        One2many task_ids
    }
    Tarea {
        Many2one sprint_id
        Many2many technology_ids
    }
    Tecnología {
        Many2many task_ids
    }
```

La cardinalidad de cada relación nos dice qué tipo de campo necesitamos en cada lado:

| Relación | Campo en Tarea | Campo en el otro modelo | ¿Qué crea en la base de datos? |
|---|---|---|---|
| Sprint 1 — N Tarea | `sprint_id` (**Many2one**) | `task_ids` (**One2many**) en Sprint | Una columna `sprint_id` en la tabla de tareas. El One2many no crea columna: es la vista inversa del Many2one |
| Tarea N — M Tecnología | `technology_ids` (**Many2many**) | `task_ids` (**Many2many**) en Tecnología | Una tabla intermedia con los ids de las dos |

!!! tip "Regla práctica"
    La clave foránea siempre va en el lado **muchos**: cada tarea guarda el sprint al que pertenece, no al revés. Por eso el **Many2one** es el que crea la columna y el **One2many** necesita saber qué Many2one tiene que «mirar».

## Campos Relacionales: Many2one

Vamos a crear una relación **Many2one** entre tareas y sprints. Primero necesitamos entender qué es un sprint:

!!! note "Sprints y Tareas"
    Un **sprint** es un ciclo de trabajo corto y repetitivo, típicamente de 1 a 4 semanas, en el que:

    - Se planifican tareas específicas (historias de usuario, bugs, mejoras)
    - Se ejecutan esas tareas con un objetivo claro
    - Se revisa el trabajo realizado al final del sprint
    - Se reflexiona sobre cómo mejorar en el siguiente sprint

    Un sprint contiene varias tareas (también llamadas issues, tickets o historias de usuario), que son las unidades de trabajo que deben completarse dentro del sprint.

### Crear el Modelo Sprint

Vamos a crear un nuevo modelo `tasks_sergio.sprint` con los siguientes campos:

- `name`
- `description`
- `start_date`
- `end_date`

Lo añadimos en el mismo fichero `models/models.py`, a continuación de la clase `Task`.

Intenta generar el código tú mismo antes de mirar la solución. Es muy sencillo porque la mayoría de los campos son iguales a los del modelo de tareas.

??? note "Modelo Sprint en models.py"
    ```python
    class Sprint(models.Model):
        _name = 'tasks_sergio.sprint'
        _description = 'Sprint de un proyecto'

        name = fields.Char(
            string="Nombre",
            required=True,
            help="Introduzca el nombre del sprint")

        description = fields.Text(
            string="Descripción",
            help="Breve descripción del sprint")

        start_date = fields.Datetime(
            string="Fecha de inicio",
            required=True,
            help="Fecha y hora de inicio del sprint")

        end_date = fields.Datetime(
            string="Fecha de fin",
            help="Fecha y hora de finalización del sprint")
    ```

Como todo modelo nuevo, necesita su línea de **permisos**. Sin ella, nadie podrá verlo:

??? note "security/ir.access.csv"
    ```csv
    id,name,model_id,group_id/id,operation,domain
    access_task_user,tasks_sergio.task user,tasks_sergio.task,base.group_user,crud,
    access_sprint_user,tasks_sergio.sprint user,tasks_sergio.sprint,base.group_user,crud,
    ```

!!! warning "Antes de continuar"
    **Actualiza el módulo** para asegurarte de que el nuevo modelo se crea correctamente en la base de datos. Puedes comprobarlo en **Ajustes → Técnico → Estructura de la base de datos → Modelos**.

### Crear la Relación Many2one

Una vez tenemos el modelo Sprint, podemos relacionarlo con las tareas. Añadimos un campo `sprint_id` en el modelo `Task`:

!!!example "Ejemplo de creación de campo Many2one"
    ```python
    sprint_id = fields.Many2one(
        'tasks_sergio.sprint',
        string="Sprint",
        ondelete='set null',
        help="Sprint al que pertenece esta tarea")
    ```

**Explicación de los parámetros**:

- `sprint_id`: Nombre del campo en el modelo actual. En la base de datos será una columna `sprint_id` con el `id` del sprint (una clave foránea)
- `fields.Many2one(...)`: Define una relación de muchos a uno
- `'tasks_sergio.sprint'`: Modelo destino de la relación (su `_name`)
- `string="Sprint"`: Etiqueta en la interfaz de usuario
- `ondelete='set null'`: Qué pasa con la tarea si se elimina su sprint
- `help`: Texto de ayuda

**Opciones de `ondelete`**:

| Valor | Comportamiento |
|-------|----------------|
| `set null` | El campo de la tarea se queda vacío y la tarea se conserva. Es el valor por defecto |
| `cascade` | Al eliminar el sprint se eliminan también sus tareas |
| `restrict` | Impide eliminar un sprint que tenga tareas |

Con esta simple línea, el **ORM** gestiona automáticamente toda la relación entre los modelos.

Para verlo, añadimos el campo a las vistas de tareas: en la vista lista y en el formulario.

```xml
<field name="sprint_id"/>
```

**Actualiza el módulo** y observa que:

- Ya tienes el nuevo campo **Sprint** en el formulario de tareas
- Puedes seleccionar un sprint existente en un desplegable
- Puedes crear nuevos sprints directamente desde el formulario de tareas, escribiendo un nombre nuevo y pulsando **Crear**

!!! info "¿Cómo sabe Odoo qué texto mostrar del sprint?"
    En el desplegable y en la lista, Odoo muestra el campo `name` del sprint. Por eso es tan importante que **todos** nuestros modelos tengan un campo `name`. Si un modelo no lo tuviera, Odoo mostraría algo poco útil como `tasks_sergio.sprint,1`. Cuando el campo que identifica el registro tiene otro nombre, se le puede indicar a Odoo con el atributo `_rec_name` del modelo (por ejemplo, `_rec_name = 'code'`).

## Campos Relacionales: One2many

La relación **One2many** es la inversa de **Many2one**. Permite que desde un registro "padre" (el sprint) podamos ver y gestionar todos sus registros "hijos" (las tareas).

En la práctica, esto significa que desde el formulario de un sprint podremos ver todas las tareas que le pertenecen.

### Crear la Relación One2many

Añadimos un campo `task_ids` en el modelo `Sprint`:

!!!example "Ejemplo de creación de campo One2many"
    ```python
    task_ids = fields.One2many(
        'tasks_sergio.task',
        'sprint_id',
        string="Tareas del sprint")
    ```

**Explicación de los parámetros**:

- `task_ids`: Nombre del campo en el modelo actual
- `'tasks_sergio.task'`: Modelo relacionado (tareas)
- `'sprint_id'`: **Campo inverso** en el modelo de tareas (el Many2one que creamos antes)
- `string="Tareas del sprint"`: Etiqueta en la interfaz

!!! warning "Campo inverso obligatorio"
    El segundo parámetro (`'sprint_id'`) es **imprescindible** y debe coincidir exactamente con el nombre del campo Many2one en el modelo de tareas. Si no existe o está mal escrito, la actualización dará error.

!!! info "Un One2many no crea ninguna columna"
    Si revisas la tabla `tasks_sergio_sprint` en la base de datos, verás que **no** tiene ninguna columna `task_ids`. La información ya está guardada en la columna `sprint_id` de la tabla de tareas: el One2many es solo una forma cómoda de consultarla desde el otro lado.

### Vistas y Menú para los Sprints

Para poder trabajar con los sprints, necesitamos sus vistas, su acción y su opción de menú. Es exactamente lo mismo que hicimos para las tareas, así que aquí tienes el código base para copiarlo y centrarnos en lo nuevo: el campo `task_ids` en el formulario.

??? note "Código base: vistas, acción y menú de sprints"
    ```xml
    <!-- Vista de lista de sprints -->
    <record model="ir.ui.view" id="sprint_view_list">
      <field name="name">tasks_sergio.sprint.list</field>
      <field name="model">tasks_sergio.sprint</field>
      <field name="arch" type="xml">
        <list>
          <field name="name"/>
          <field name="start_date"/>
          <field name="end_date"/>
        </list>
      </field>
    </record>

    <!-- Vista de formulario de sprints -->
    <record model="ir.ui.view" id="sprint_view_form">
      <field name="name">tasks_sergio.sprint.form</field>
      <field name="model">tasks_sergio.sprint</field>
      <field name="arch" type="xml">
        <form>
          <sheet>
            <group>
              <field name="name"/>
              <field name="description"/>
              <field name="start_date"/>
              <field name="end_date"/>
            </group>
            <field name="task_ids"/>
          </sheet>
        </form>
      </field>
    </record>

    <!-- Acción de sprints -->
    <record model="ir.actions.act_window" id="sprint_action">
      <field name="name">Sprints</field>
      <field name="res_model">tasks_sergio.sprint</field>
      <field name="view_mode">list,form</field>
    </record>
    ```

    Y en la zona de menús, debajo del menú de tareas:

    ```xml
    <menuitem name="Sprints" id="menu_sprints" parent="menu_management"
              action="sprint_action" sequence="20"/>
    ```

    Añade también `sequence="10"` al menú de Tareas para que aparezca el primero.

Fíjate en que el campo `task_ids` lo hemos puesto **fuera** del `<group>`: así ocupa todo el ancho del formulario y se muestra como una tabla con las tareas del sprint.

Gracias a esta definición, desde el formulario de un sprint podemos:

- Ver todas las tareas relacionadas
- Crear nuevas tareas directamente (**Añadir una línea**)
- Editar o eliminar tareas existentes

Ejemplo visual de la relación:

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/13_EjemploOne2Many.png){ width="75%" }
  <figcaption>Ejemplo de relación One2many: desde un Sprint se ven todas sus Tareas</figcaption>
</figure>

## Campos Relacionales: Many2many

Los **campos relacionales Many2many** permiten establecer una relación de muchos a muchos entre dos modelos. Esto significa que un registro de un modelo puede estar vinculado a varios registros de otro modelo, y viceversa.

**Ejemplo**: Un estudiante puede estar inscrito en varios cursos, y cada curso puede tener varios estudiantes.

### Caso de Uso: Tecnologías

Vamos a crear un modelo **Tecnología** que liste las diferentes tecnologías que pueden usarse en una tarea (Python, Java, JavaScript, PostgreSQL, etc.). De esta forma:

- Una tarea puede requerir muchas tecnologías
- Cada tecnología puede usarse en muchas tareas

### Crear el Modelo Tecnología

Crea un modelo `tasks_sergio.technology` con los siguientes campos:

- `name`
- `description`
- `image`: el logo de la tecnología, de 256x256 píxeles como máximo

??? note "Modelo Tecnología en models.py"
    ```python
    class Technology(models.Model):
        _name = 'tasks_sergio.technology'
        _description = 'Tecnología'

        name = fields.Char(
            string="Nombre",
            required=True,
            help="Nombre de la tecnología")

        description = fields.Text(
            string="Descripción",
            help="Breve descripción de la tecnología")

        image = fields.Image(
            string="Logo",
            max_width=256,
            max_height=256,
            help="Logo de la tecnología")
    ```

!!! note "Campo Image"
    Los parámetros `max_width` y `max_height` redimensionan automáticamente la imagen si es mayor. Odoo no guarda la imagen en la tabla del modelo, sino como un **adjunto** en el *filestore* (la carpeta de datos de Odoo, en nuestro caso el volumen `odoo-data`).

No te olvides de añadir su línea de permisos en `security/ir.access.csv`:

```csv
access_technology_user,tasks_sergio.technology user,tasks_sergio.technology,base.group_user,crud,
```

### Crear la Relación Many2many

Ahora creamos un campo en cada modelo para establecer la relación en los dos sentidos.

**En el modelo Task**:

!!!example "Ejemplo de creación de campo Many2many. Tecnologías"
    ```python
    technology_ids = fields.Many2many(
        'tasks_sergio.technology',
        string="Tecnologías",
        help="Tecnologías que se usan en esta tarea")
    ```

**En el modelo Technology** (relación inversa):

!!!example "Ejemplo de creación de campo Many2many. Tareas"
    ```python
    task_ids = fields.Many2many(
        'tasks_sergio.task',
        string="Tareas",
        help="Tareas en las que se usa esta tecnología")
    ```

Así de sencillo. Al actualizar el módulo, Odoo crea automáticamente una **tabla intermedia** con un nombre formado por las dos tablas en orden alfabético, `tasks_sergio_task_tasks_sergio_technology_rel`, con dos columnas: `tasks_sergio_task_id` y `tasks_sergio_technology_id`. Como el nombre se genera igual desde los dos modelos, ambos campos comparten la misma tabla y la relación funciona en los dos sentidos: si añades Python a una tarea, la tarea aparecerá en la ficha de Python.

??? tip "Ampliación: indicar la tabla intermedia explícitamente"
    Si quieres controlar el nombre de la tabla intermedia y de sus columnas, o si necesitas **dos** relaciones Many2many distintas entre los mismos modelos (en ese caso es obligatorio, porque si no compartirían tabla), puedes indicarlos con parámetros:

    ```python
    # En Task
    technology_ids = fields.Many2many(
        comodel_name='tasks_sergio.technology',
        relation='task_technology_rel',
        column1='task_id',
        column2='technology_id',
        string="Tecnologías")

    # En Technology
    task_ids = fields.Many2many(
        comodel_name='tasks_sergio.task',
        relation='task_technology_rel',
        column1='technology_id',
        column2='task_id',
        string="Tareas")
    ```

    - `comodel_name`: Modelo con el que se relaciona
    - `relation`: Nombre de la tabla intermedia en la base de datos
    - `column1`: Columna de la tabla intermedia que apunta al modelo **actual**
    - `column2`: Columna que apunta al **otro** modelo

    Fíjate en que `relation` es **idéntico** en los dos modelos, y que `column1` y `column2` están **intercambiados**: cada modelo indica primero su propia columna.

    Puedes comprobar la tabla desde psql con `\d task_technology_rel`.

### Vistas y Menú para las Tecnologías

De nuevo, te damos el código base de las vistas, la acción y el menú:

??? note "Código base: vistas, acción y menú de tecnologías"
    ```xml
    <!-- Vista de lista de tecnologías -->
    <record model="ir.ui.view" id="technology_view_list">
      <field name="name">tasks_sergio.technology.list</field>
      <field name="model">tasks_sergio.technology</field>
      <field name="arch" type="xml">
        <list>
          <field name="name"/>
          <field name="description"/>
        </list>
      </field>
    </record>

    <!-- Vista de formulario de tecnologías -->
    <record model="ir.ui.view" id="technology_view_form">
      <field name="name">tasks_sergio.technology.form</field>
      <field name="model">tasks_sergio.technology</field>
      <field name="arch" type="xml">
        <form>
          <sheet>
            <field name="image" widget="image" class="oe_avatar"/>
            <group>
              <field name="name"/>
              <field name="description"/>
              <field name="task_ids" widget="many2many_tags"/>
            </group>
          </sheet>
        </form>
      </field>
    </record>

    <!-- Acción de tecnologías -->
    <record model="ir.actions.act_window" id="technology_action">
      <field name="name">Tecnologías</field>
      <field name="res_model">tasks_sergio.technology</field>
      <field name="view_mode">list,form</field>
    </record>
    ```

    Y en la zona de menús:

    ```xml
    <menuitem name="Tecnologías" id="menu_technologies" parent="menu_management"
              action="technology_action" sequence="30"/>
    ```

    El widget `image` con la clase `oe_avatar` muestra el logo como una imagen pequeña en la esquina superior derecha del formulario.

Y en el formulario de tareas añadimos el campo `technology_ids`.

### Widgets para Many2many

Al añadir el campo en la vista, puedes usar diferentes **widgets** para cambiar su apariencia:

**Widget por defecto** (una tabla con los registros relacionados):
```xml
<field name="technology_ids"/>
```

**Widget de etiquetas** (recomendado para Many2many):
```xml
<field name="technology_ids" widget="many2many_tags"/>
```

El widget `many2many_tags` muestra cada tecnología como una etiqueta (*tag*), siendo más visual y compacto. Pruébalos los dos en el formulario de tareas y quédate con el de etiquetas.

!!! tip "Más widgets disponibles"
    Puedes consultar todos los [widgets de campo disponibles en la documentación oficial](https://www.odoo.com/documentation/20.0/developer/reference/frontend/javascript_reference.html#reference-js-widgets). Veremos más en el apartado de mejora de vistas.

Gracias a esta configuración, es posible seleccionar y gestionar fácilmente las tecnologías asociadas a una tarea desde su formulario, y ver desde cada tecnología en qué tareas se usa.

??? note "Código completo de la sesión"

    **`models/models.py`**

    ```python
    from odoo import models, fields


    class Task(models.Model):
        _name = 'tasks_sergio.task'
        _description = 'Tarea de un proyecto'

        name = fields.Char(
            string="Nombre",
            required=True,
            help="Introduzca el nombre de la tarea")

        description = fields.Text(
            string="Descripción",
            help="Breve descripción de la tarea")

        start_date = fields.Datetime(
            string="Fecha de inicio",
            required=True,
            help="Fecha y hora de inicio de la tarea")

        end_date = fields.Datetime(
            string="Fecha de fin",
            help="Fecha y hora de finalización de la tarea")

        is_done = fields.Boolean(
            string="Finalizada",
            help="Indica si la tarea ha sido finalizada o no")

        priority = fields.Selection(
            selection=[
                ('low', 'Baja'),
                ('medium', 'Media'),
                ('high', 'Alta'),
            ],
            string="Prioridad",
            help="Prioridad de la tarea")

        sprint_id = fields.Many2one(
            'tasks_sergio.sprint',
            string="Sprint",
            ondelete='set null',
            help="Sprint al que pertenece esta tarea")

        technology_ids = fields.Many2many(
            'tasks_sergio.technology',
            string="Tecnologías",
            help="Tecnologías que se usan en esta tarea")


    class Sprint(models.Model):
        _name = 'tasks_sergio.sprint'
        _description = 'Sprint de un proyecto'

        name = fields.Char(
            string="Nombre",
            required=True,
            help="Introduzca el nombre del sprint")

        description = fields.Text(
            string="Descripción",
            help="Breve descripción del sprint")

        start_date = fields.Datetime(
            string="Fecha de inicio",
            required=True,
            help="Fecha y hora de inicio del sprint")

        end_date = fields.Datetime(
            string="Fecha de fin",
            help="Fecha y hora de finalización del sprint")

        task_ids = fields.One2many(
            'tasks_sergio.task',
            'sprint_id',
            string="Tareas del sprint")


    class Technology(models.Model):
        _name = 'tasks_sergio.technology'
        _description = 'Tecnología'

        name = fields.Char(
            string="Nombre",
            required=True,
            help="Nombre de la tecnología")

        description = fields.Text(
            string="Descripción",
            help="Breve descripción de la tecnología")

        image = fields.Image(
            string="Logo",
            max_width=256,
            max_height=256,
            help="Logo de la tecnología")

        task_ids = fields.Many2many(
            'tasks_sergio.task',
            string="Tareas",
            help="Tareas en las que se usa esta tecnología")
    ```

    **`security/ir.access.csv`**

    ```csv
    id,name,model_id,group_id/id,operation,domain
    access_task_user,tasks_sergio.task user,tasks_sergio.task,base.group_user,crud,
    access_sprint_user,tasks_sergio.sprint user,tasks_sergio.sprint,base.group_user,crud,
    access_technology_user,tasks_sergio.technology user,tasks_sergio.technology,base.group_user,crud,
    ```

    **`views/views.xml`**

    ```xml
    <odoo>
      <data>
        <!-- ==================== TAREAS ==================== -->
        <record model="ir.ui.view" id="task_view_list">
          <field name="name">tasks_sergio.task.list</field>
          <field name="model">tasks_sergio.task</field>
          <field name="arch" type="xml">
            <list>
              <field name="name"/>
              <field name="priority"/>
              <field name="sprint_id"/>
              <field name="is_done"/>
            </list>
          </field>
        </record>

        <record model="ir.ui.view" id="task_view_form">
          <field name="name">tasks_sergio.task.form</field>
          <field name="model">tasks_sergio.task</field>
          <field name="arch" type="xml">
            <form>
              <sheet>
                <group>
                  <field name="name"/>
                  <field name="description"/>
                  <field name="priority"/>
                  <field name="start_date"/>
                  <field name="end_date"/>
                  <field name="is_done"/>
                  <field name="sprint_id"/>
                  <field name="technology_ids" widget="many2many_tags"/>
                </group>
              </sheet>
            </form>
          </field>
        </record>

        <record model="ir.actions.act_window" id="task_action">
          <field name="name">Tareas</field>
          <field name="res_model">tasks_sergio.task</field>
          <field name="view_mode">list,form</field>
        </record>

        <!-- ==================== SPRINTS ==================== -->
        <record model="ir.ui.view" id="sprint_view_list">
          <field name="name">tasks_sergio.sprint.list</field>
          <field name="model">tasks_sergio.sprint</field>
          <field name="arch" type="xml">
            <list>
              <field name="name"/>
              <field name="start_date"/>
              <field name="end_date"/>
            </list>
          </field>
        </record>

        <record model="ir.ui.view" id="sprint_view_form">
          <field name="name">tasks_sergio.sprint.form</field>
          <field name="model">tasks_sergio.sprint</field>
          <field name="arch" type="xml">
            <form>
              <sheet>
                <group>
                  <field name="name"/>
                  <field name="description"/>
                  <field name="start_date"/>
                  <field name="end_date"/>
                </group>
                <field name="task_ids"/>
              </sheet>
            </form>
          </field>
        </record>

        <record model="ir.actions.act_window" id="sprint_action">
          <field name="name">Sprints</field>
          <field name="res_model">tasks_sergio.sprint</field>
          <field name="view_mode">list,form</field>
        </record>

        <!-- ==================== TECNOLOGÍAS ==================== -->
        <record model="ir.ui.view" id="technology_view_list">
          <field name="name">tasks_sergio.technology.list</field>
          <field name="model">tasks_sergio.technology</field>
          <field name="arch" type="xml">
            <list>
              <field name="name"/>
              <field name="description"/>
            </list>
          </field>
        </record>

        <record model="ir.ui.view" id="technology_view_form">
          <field name="name">tasks_sergio.technology.form</field>
          <field name="model">tasks_sergio.technology</field>
          <field name="arch" type="xml">
            <form>
              <sheet>
                <field name="image" widget="image" class="oe_avatar"/>
                <group>
                  <field name="name"/>
                  <field name="description"/>
                  <field name="task_ids" widget="many2many_tags"/>
                </group>
              </sheet>
            </form>
          </field>
        </record>

        <record model="ir.actions.act_window" id="technology_action">
          <field name="name">Tecnologías</field>
          <field name="res_model">tasks_sergio.technology</field>
          <field name="view_mode">list,form</field>
        </record>

        <!-- ==================== MENÚS ==================== -->
        <menuitem name="Tareas Sergio" id="menu_root" sequence="1"/>
        <menuitem name="Gestión" id="menu_management" parent="menu_root"/>
        <menuitem name="Tareas" id="menu_tasks" parent="menu_management"
                  action="task_action" sequence="10"/>
        <menuitem name="Sprints" id="menu_sprints" parent="menu_management"
                  action="sprint_action" sequence="20"/>
        <menuitem name="Tecnologías" id="menu_technologies" parent="menu_management"
                  action="technology_action" sequence="30"/>
      </data>
    </odoo>
    ```

---

## 🧩 Tu Turno: Gestor de Cocina

Ahora vas a aplicar todo lo aprendido sobre campos básicos y relaciones al proyecto de cocina.

### Objetivos y Contexto

En esta sesión ampliarás el modelo **Plato** con más campos y crearás tres nuevos modelos relacionados:

- **Categorías**: Tipo de plato (Entrante, Principal, Postre, Bebida...)
- **Menús**: Agrupaciones de platos (menú del día, menú de fin de semana, menú degustación...)
- **Ingredientes**: Ingredientes que contiene cada plato, indicando si son alérgenos

Aplicarás los tres tipos de relaciones:

- **Many2one**: Plato → Categoría (un plato es de una sola categoría)
- **One2many**: Categoría → Platos (desde una categoría ves todos sus platos)
- **Many2many**: Menú ↔ Platos (un menú tiene muchos platos y un plato puede estar en muchos menús)
- **Many2many**: Plato ↔ Ingredientes

### Pasos a Realizar

1. **Ampliar el modelo Plato con nuevos campos básicos**
    - `price`: tipo `Float` (obligatorio)
    - `preparation_time`: tipo `Integer` (en minutos)
    - `available`: tipo `Boolean`. Añade el parámetro `default=True` para que los platos nuevos aparezcan marcados como disponibles (veremos los valores por defecto con detalle más adelante)

    Añade los parámetros `string` (en castellano) y `help` a todos los campos, y `required` donde corresponda. Actualiza el módulo.

2. **Actualizar las vistas de Plato**
    - Vista lista: `name`, `price`, `available`
    - Vista formulario: todos los campos organizados en un `<group>`

3. **Crear el modelo Categoría** (`kitchen_tunombre.category`)
    - `name`: Char (obligatorio)
    - Añade su línea de permisos en `ir.access.csv` y actualiza

4. **Crear la relación Many2one: Plato → Categoría**
    - Campo `category_id` en el modelo Plato
    - `ondelete='set null'`

5. **Crear la relación One2many: Categoría → Platos**
    - Campo `dish_ids` en el modelo Categoría, usando el campo inverso `category_id`

6. **Crear el modelo Menú** (`kitchen_tunombre.menu`)
    - `name`: Char (obligatorio)
    - `description`: Text
    - `menu_type`: Selection con las opciones Diario (`daily`), Fin de semana (`weekend`) y Degustación (`tasting`)
    - `start_date`: Date (obligatorio)
    - `end_date`: Date
    - `is_active`: Boolean

7. **Crear el modelo Ingrediente** (`kitchen_tunombre.ingredient`)
    - `name`: Char (obligatorio)
    - `is_allergen`: Boolean
    - `description`: Text

8. **Crear las relaciones Many2many**
    - Menú ↔ Platos: `dish_ids` en Menú y `menu_ids` en Plato
    - Plato ↔ Ingredientes: `ingredient_ids` en Plato y `dish_ids` en Ingrediente

9. **Configurar permisos para los nuevos modelos**
    - Añade en `ir.access.csv` una línea por cada modelo nuevo

10. **Crear vistas, acciones y menús para los nuevos modelos**

    Estructura de menús sugerida:
    ```
    Cocina
    └── Carta
        ├── Platos
        ├── Categorías
        ├── Menús
        └── Ingredientes
    ```

11. **Probar el widget many2many_tags**

    En la vista de Plato:
    ```xml
    <field name="menu_ids" widget="many2many_tags"/>
    <field name="ingredient_ids" widget="many2many_tags"/>
    ```

!!! warning "¿Por qué `is_active` y no `active`?"
    En Odoo, un campo que se llame exactamente `active` es **especial**: si vale `False`, el registro se considera **archivado** y desaparece de las listas y búsquedas. Como aquí solo queremos un indicador normal, lo llamamos `is_active`.

### Verificaciones y Resultado Esperado

Comprueba que:

- Los nuevos campos aparecen correctamente en los formularios
- Los campos obligatorios funcionan
- Puedes seleccionar una categoría desde un plato
- Desde una categoría ves todos sus platos
- Puedes añadir varios platos a un menú, y un mismo plato a varios menús
- Desde un plato ves en qué menús aparece
- Puedes asociar múltiples ingredientes a un plato
- Los menús e ingredientes se muestran como etiquetas en el formulario de Plato

!!!example "Por ejemplo, puedes utilizar estos datos de prueba"

    **Categorías**: Entrante, Principal, Postre

    **Ingredientes**:

    - Tomate (no alérgeno)
    - Gluten (alérgeno)
    - Huevo (alérgeno)
    - Lechuga (no alérgeno)

    **Pizza Margarita actualizada**:

    - Precio: 12.50
    - Tiempo de preparación: 15 minutos
    - Categoría: Principal
    - Disponible: Sí
    - Ingredientes: Tomate, Gluten

    **Menús**:

    - **Menú de Mediodía** (Diario, fecha de inicio: hoy): Ensalada César, Pizza Margarita, Tiramisú
    - **Menú de Fin de Semana** (Fin de semana): Pizza Margarita, Tiramisú

    **Resultado final**: Cuatro modelos relacionados (Plato, Categoría, Menú e Ingrediente) con los tres tipos de relaciones funcionando correctamente.

!!!question "Preguntas para Reflexionar"

    1. ¿Qué tablas nuevas aparecen en la base de datos? ¿Cuántas son tablas intermedias y cómo se llaman?
    2. ¿Por qué el campo `dish_ids` de Categoría no crea ninguna columna en la tabla de categorías?
    3. ¿Qué pasaría con los platos si borras una categoría con `ondelete='set null'`? ¿Y con `ondelete='restrict'`?
    4. ¿Por qué la relación Menú ↔ Platos es Many2many y no Many2one?

## Enlaces de interés

- [Documentación oficial: Referencia de campos del ORM (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#reference-orm-fields)
- [Documentación oficial: Server framework 101 - Models and basic fields (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/03_basicmodel.html)
- [Documentación oficial: Server framework 101 - Relations between models (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/07_relations.html)
- [Documentación oficial: Widgets de campo (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/frontend/javascript_reference.html#reference-js-widgets)
