---
title: Campos computados
description: Creación y uso de campos computados en Odoo 20 y reorganización del módulo en un fichero por modelo
---

# Campos Computados

Seguimos con el módulo `tasks_sergio` del apartado anterior. Ahora vamos a crear **campos computados**, es decir, campos cuyo valor **no** introduce el usuario, sino que Odoo lo calcula automáticamente a partir de otros campos. Son fundamentales para mantener los datos coherentes y automatizar procesos.

Al final del apartado **reorganizaremos el módulo** para que cada modelo tenga sus propios ficheros, antes de que el proyecto crezca demasiado.

!!! note "Documentación de desarrollo ORM"
    Puedes consultar la [referencia de campos computados del ORM de Odoo 20](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#computed-fields) y el capítulo [Computed Fields And Onchanges](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/08_compute_onchange.html) del tutorial oficial.

## ¿Qué es un Campo Computado?

Un campo computado es un campo cuyo valor se calcula mediante un método Python en lugar de introducirlo el usuario.

**Características**:

- El valor se genera automáticamente
- Se calcula mediante un método del modelo
- Puede guardarse en la base de datos o calcularse cada vez que se necesita
- Depende de otros campos del modelo (o de modelos relacionados)
- En el formulario aparece como **solo lectura**: el usuario no puede escribir en él

**Casos de uso comunes**:

- Códigos automáticos (referencias, SKU)
- Totales y subtotales
- Fechas calculadas
- Estados derivados de otras condiciones
- Contadores y estadísticas

## Primer Ejemplo: Código de la Tarea

Vamos a crear un campo `code` que genere automáticamente un código para cada tarea:

- Si la tarea **no tiene sprint**: `TSK_<id>` (por ejemplo, `TSK_42`)
- Si **tiene sprint**: `<NOMBRE DEL SPRINT>_<id>` (por ejemplo, `SPRINT 1_42`)

!!! note "El campo id"
    Todos los modelos de Odoo tienen un campo `id`: la clave primaria que Odoo genera automáticamente al guardar el registro. No hace falta declararlo.

### Versión 1: el Campo Más Sencillo

Definimos el campo con el parámetro `compute`, que indica el **nombre del método** que calculará su valor:

```python
# En la clase Task de models.py
code = fields.Char(
    string="Código",
    compute="_compute_code",
    help="Código generado automáticamente a partir del sprint")
```

Y añadimos el método dentro de la misma clase:

```python
def _compute_code(self):
    for task in self:
        if not task.sprint_id:
            task.code = "TSK_" + str(task.id)
        else:
            task.code = task.sprint_id.name.upper() + "_" + str(task.id)
```

!!! tip "Nombre del método"
    Por convención, los métodos de cálculo se llaman `_compute_<nombre del campo>`: `_compute_code`, `_compute_total`... Así se identifican de un vistazo.

**Explicación del código**:

- `self` no es una tarea, es un **conjunto de registros** (*recordset*): Odoo puede pedir el cálculo de muchas tareas a la vez. Por eso **siempre** recorremos `self` con un `for`
- `task.sprint_id` es el sprint de la tarea (o vacío si no tiene)
- `task.sprint_id.name.upper()` es el nombre del sprint en mayúsculas
- El método **siempre debe asignar un valor** al campo, en todos los casos (por eso hay un `if` y un `else`)

!!! tip "¿Cuántos registros trae `self`?"
    `self` es siempre un **conjunto de registros** (0, 1 o muchos); por eso recorremos con `for`. Cuáles trae depende de quién dispara el cálculo:

    * **En el formulario, mientras editas:** solo ese registro. Suele ser un registro nuevo (aún sin `id` real) que vive en memoria.
    * **En una vista de lista:** todos los registros visibles que necesiten el valor (por ejemplo, 80 tareas). Odoo los calcula en lote, con una sola llamada.
    * **Con `store=True` y un cambio en una dependencia:** todos los registros afectados. Por ejemplo, si renombras un sprint, `self` trae todas sus tareas.
    * **Al instalar o actualizar el módulo y añadir el campo almacenado:** todos los registros existentes de golpe.

    Para comprobarlo, añade al método:

    ```python
    print("SELF", self, flush=True)
    ```

    y mira el log con `docker logs -f odoo_sergio`.

Añadimos el campo a las vistas de lista y formulario de tareas, como cualquier otro campo:

```xml
<field name="code"/>
```

Y **actualizamos el módulo** (Aplicaciones → ⋮ → **Actualizar**), porque hemos añadido un campo nuevo.

### ¿Funciona Bien? Dos Problemas

Si probamos esta versión en Odoo 20, aparecen **dos problemas**:

1. **Al crear una tarea nueva**, el código muestra algo como `TSK_NewId_0x7f18239...`. Mientras no se guarda, la tarea todavía no tiene `id` real, y Odoo usa un identificador temporal (`NewId`).
2. **Si cambias el sprint de una tarea**, el código **no se actualiza** en el formulario hasta que guardas. Odoo no sabe que el código depende del sprint.

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/14_CodigoNewId.png){ width="75%" }
  <figcaption>Ejemplo de formulario de una tarea nueva (sin guardar) en el que el campo Código muestra "TSK_NewId_0x..."</figcaption>
</figure>


### Versión 2: Usando decorador `@api.depends` y `_origin`

Arreglamos los dos problemas:

```python
from odoo import api, fields, models

...

    @api.depends('sprint_id.name')
    def _compute_code(self):
        for task in self:
            if not task._origin.id:
                task.code = False
            elif not task.sprint_id:
                task.code = "TSK_" + str(task._origin.id)
            else:
                task.code = task.sprint_id.name.upper() + "_" + str(task._origin.id)
```

**1. El decorador `@api.depends`** indica de qué campos depende el cálculo:

- Cada vez que cambia el sprint de la tarea (`sprint_id`) **o el nombre de ese sprint** (`sprint_id.name`), Odoo recalcula el código
- Funciona también **en el formulario, antes de guardar**: cambias el sprint y el código cambia al momento
- Con el punto (`sprint_id.name`) podemos depender de campos de **otro modelo** relacionado
- Hay que importar `api` en la primera línea del fichero

**2. `task._origin.id`**:

!!! info "Mientras editas, Odoo trabaja con una copia"
    Cuando editas un registro en un formulario, Odoo no trabaja con el registro guardado, sino con una **copia temporal** que todavía no está en la base de datos. Por eso `task.id` no tiene el número real mientras editas.

    `task._origin` es el **registro tal como está guardado** en la base de datos. Así:

    - Si la tarea **ya existe**, `task._origin.id` es su número real (`1`, `2`, `42`...)
    - Si la tarea **es nueva** y todavía no se ha guardado, `task._origin.id` está vacío. En ese caso dejamos el código vacío (`False`) y se generará al guardar

    Si usamos `task.id` en lugar de `task._origin.id`, el código **se queda en blanco** mientras editas una tarea que ya existe. Pruébalo.

### Verificación

1. Crea una tarea nueva: el código aparece **vacío** hasta que la guardas
2. Guárdala sin sprint: el código es `TSK_<id>`
3. Asígnale un sprint **sin guardar**: el código cambia al momento a `<SPRINT>_<id>`
4. Cambia el nombre del sprint y vuelve a la tarea: el código usa el nombre nuevo
5. Intenta escribir en el campo Código: no puedes, es de solo lectura

### ¿Se Guarda en la Base de Datos?

Por defecto, un campo computado **no se guarda** en la base de datos: se calcula cada vez que se muestra. Puedes comprobarlo desde Odoo (con el modo desarrollador activado):

1. Ve a **Ajustes → Técnico → Estructura de la base de datos → Campos**
2. Busca el campo `code` del modelo `tasks_sergio.task` y ábrelo
3. La casilla **Almacenado** está **desmarcada**

??? tip "Ampliación: comprobarlo directamente en PostgreSQL"
    Si te conectas a PostgreSQL (con `psql` o DBeaver, como vimos en el apartado 6.1), puedes ver las columnas de la tabla de tareas:

    ```sql
    \d tasks_sergio_task
    ```

    No encontrarás ninguna columna `code`.

## Campo Computado Almacenado: Fecha de Fin del Sprint

A veces nos interesa que el valor calculado **se guarde** en la base de datos:

- Para poder **buscar, filtrar y agrupar** por ese campo
- Para no repetir un cálculo costoso cada vez que se lee
- Para usarlo en informes o gráficas

En ese caso añadimos `store=True`, y entonces Odoo solo recalcula el valor cuando cambian los campos indicados en `@api.depends`.

### Caso de Uso: la Duración del Sprint

Hasta ahora, en un sprint el usuario escribía a mano la fecha de inicio y la fecha de fin. Vamos a cambiarlo:

- `start_date`: fecha de inicio, la escribe el usuario (ya la tenemos)
- `duration`: **nuevo campo**, duración en días (`Integer`)
- `end_date`: pasa a ser un **campo computado almacenado**: inicio + duración

??? note "Modelo Sprint en models.py"
    ```python
    from datetime import timedelta

    from odoo import api, fields, models

    ...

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

        duration = fields.Integer(
            string="Duración (días)",
            help="Número de días que dura el sprint")

        end_date = fields.Datetime(
            string="Fecha de fin",
            compute="_compute_end_date",
            store=True,
            help="Se calcula sumando la duración a la fecha de inicio")

        task_ids = fields.One2many(
            'tasks_sergio.task',
            'sprint_id',
            string="Tareas del sprint")

        @api.depends('start_date', 'duration')
        def _compute_end_date(self):
            for sprint in self:
                if sprint.start_date and sprint.duration > 0:
                    sprint.end_date = sprint.start_date + timedelta(days=sprint.duration)
                else:
                    sprint.end_date = sprint.start_date
    ```

En la vista de formulario del sprint, añadimos `duration` entre las dos fechas:

```xml
<field name="start_date"/>
<field name="duration"/>
<field name="end_date"/>
```

### Aspectos Clave de la Implementación

**1. `store=True`**:

- El valor calculado **se guarda** en la base de datos (ahora sí hay columna `end_date`)
- Se puede buscar, filtrar y agrupar por ese campo
- No se recalcula en cada lectura, solo cuando cambian sus dependencias

**2. `@api.depends('start_date', 'duration')`**:

- En un campo almacenado es **imprescindible**: sin él, Odoo no sabría cuándo recalcular el valor guardado
- La fecha de fin se recalcula cuando cambia la fecha de inicio o la duración

**3. La lógica del método**:

- Comprueba que hay fecha de inicio y una duración mayor que cero
- Suma la duración en días a la fecha de inicio
- Si falta algún dato, usa la fecha de inicio como fecha de fin (recuerda: **siempre** hay que asignar un valor)

**4. `timedelta`**:

- Viene de la librería estándar de Python (`from datetime import timedelta`)
- `timedelta(days=14)` representa 14 días, y se puede sumar a una fecha

Actualiza el módulo (hemos añadido un campo nuevo y la columna `end_date` cambia de comportamiento).

!!! warning "Los sprints que ya tenías no se recalculan solos"
    Al convertir `end_date` en un campo computado, los sprints que **ya estaban guardados conservan la fecha de fin antigua** (o vacía). Solo se recalcula cuando cambias su fecha de inicio o su duración. Abre tus sprints antiguos e indica la duración para que se recalcule la fecha de fin.

### Comportamiento

Al crear o editar un sprint:

1. El usuario introduce la fecha de inicio: 01/12/2026 08:00
2. El usuario introduce la duración: 14 días
3. Odoo calcula al momento la fecha de fin: 15/12/2026 08:00
4. Al guardar, el valor se almacena en la base de datos

Comprueba en **Ajustes → Técnico → Estructura de la base de datos → Campos** que ahora el campo `end_date` del modelo `tasks_sergio.sprint` tiene la casilla **Almacenado** marcada.

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/15_EjemploCampoCalculado.png){ width="75%" }
  <figcaption>Ejemplo de funcionamiento de campo calculado con almacenamiento</figcaption>
</figure>

## Comparativa: Con y Sin Almacenamiento

| Característica | Sin `store` | Con `store=True` |
|----------------|-------------|------------------|
| **Almacenamiento** | No se guarda en BD | Se guarda en BD |
| **Cálculo** | Cada vez que se lee | Solo cuando cambian sus dependencias |
| **Búsquedas, filtros y agrupaciones** | No | Sí |
| **Lectura** | Más lenta (calcula cada vez) | Más rápida (ya está calculado) |
| **Uso de disco** | Ninguno | Ocupa una columna |
| **`@api.depends`** | Recomendable (actualiza el formulario al momento) | Imprescindible |

**Cuándo usar cada tipo**:

- **Sin almacenamiento** (sin `store`):
    - Cálculos sencillos y rápidos
    - No necesitas buscar, filtrar ni agrupar por ese campo
    - Ejemplo: formatear un texto, concatenar, un precio con IVA

- **Con almacenamiento** (`store=True`):
    - Cálculos costosos
    - Necesitas buscar, filtrar o agrupar por ese campo
    - Lo usarás en informes o gráficas
    - Ejemplo: totales, fechas calculadas, contadores

## Solución de Problemas

| Síntoma o error | Causa | Solución |
|---|---|---|
| `column ... does not exist` | Has añadido un campo (con `store=True`) y solo has reiniciado | **Actualiza el módulo**: reiniciar no es actualizar |
| El campo no cambia en el formulario hasta que guardas | Falta `@api.depends` o le falta algún campo | Añade al decorador todos los campos que usa el cálculo |
| `ValueError: Compute method failed to assign tasks_sergio.task(...).code` | En algún caso el método no asigna valor al campo | Revisa que **todas** las ramas del `if` asignan un valor |
| El código muestra `NewId_0x...` | Usas `task.id` en un registro que aún no se ha guardado | Usa `task._origin.id` y contempla el caso de registro nuevo |
| Error de recursión | El campo depende de sí mismo, o el método modifica un campo del que depende | No pongas el propio campo en `@api.depends` ni modifiques sus dependencias dentro del método |

!!! tip "Buenas prácticas"

    1. **Nombra los métodos con el prefijo `_compute_`**: `_compute_code`, `_compute_end_date`
    2. **Usa siempre `@api.depends`** con todos los campos que intervienen en el cálculo
    3. **Recorre siempre `self` con un `for`**: el método puede recibir muchos registros
    4. **Asigna un valor en todos los casos**, también cuando faltan datos
    5. **Usa `store=True` solo cuando lo necesites**: búsquedas, filtros, agrupaciones o cálculos costosos

??? note "Código completo de la sesión"
    **models.py**
    ```python
    from datetime import timedelta

    from odoo import api, fields, models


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

        code = fields.Char(
            string="Código",
            compute="_compute_code",
            help="Código generado automáticamente a partir del sprint")

        @api.depends('sprint_id.name')
        def _compute_code(self):
            for task in self:
                if not task._origin.id:
                    task.code = False
                elif not task.sprint_id:
                    task.code = "TSK_" + str(task._origin.id)
                else:
                    task.code = task.sprint_id.name.upper() + "_" + str(task._origin.id)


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

        duration = fields.Integer(
            string="Duración (días)",
            help="Número de días que dura el sprint")

        end_date = fields.Datetime(
            string="Fecha de fin",
            compute="_compute_end_date",
            store=True,
            help="Se calcula sumando la duración a la fecha de inicio")

        task_ids = fields.One2many(
            'tasks_sergio.task',
            'sprint_id',
            string="Tareas del sprint")

        @api.depends('start_date', 'duration')
        def _compute_end_date(self):
            for sprint in self:
                if sprint.start_date and sprint.duration > 0:
                    sprint.end_date = sprint.start_date + timedelta(days=sprint.duration)
                else:
                    sprint.end_date = sprint.start_date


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

    **views/views.xml**
    ```xml
    <odoo>
      <data>
        <!-- ==================== TAREAS ==================== -->
        <record model="ir.ui.view" id="task_view_list">
          <field name="name">tasks_sergio.task.list</field>
          <field name="model">tasks_sergio.task</field>
          <field name="arch" type="xml">
            <list>
              <field name="code"/>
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
                  <field name="code"/>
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
                  <field name="duration"/>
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

## Reorganizar el Proyecto: un Fichero por Modelo

Hasta ahora hemos puesto **todos los modelos** en `models/models.py` y **todas las vistas** en `views/views.xml`. Con tres modelos, `models.py` ya supera las 100 líneas y `views.xml` las 120, y en los próximos apartados vamos a añadir validaciones, valores por defecto, nuevos modelos y herencia. Si seguimos así, en pocas sesiones tendremos ficheros de cientos de líneas en los que será muy difícil encontrar nada: el proyecto se vuelve **inmanejable**.

Por eso, antes de que crezca más, lo reorganizamos:

- **Un fichero Python por modelo** dentro de `models/`
- **Un fichero XML de vistas por modelo** dentro de `views/` (con sus vistas y su acción)
- **Un fichero solo para los menús**

**Ventajas**:

- Encuentras cualquier cosa al momento: ¿algo de sprints? → `sprint.py` y `sprint_views.xml`
- Es la **convención de Odoo**: así están organizados todos los módulos oficiales, y así los encontrarás si buscas ejemplos
- En Git, cada cambio afecta a ficheros más pequeños y el historial de commits es mucho más claro
- Cuando creemos un modelo nuevo, solo hay que añadir ficheros nuevos, sin tocar los demás

!!! note "No cambia nada para el usuario"
    Vamos a **mover** código, no a cambiarlo. Después de reorganizar, el módulo debe funcionar exactamente igual que antes. Si algo cambia, nos hemos equivocado al mover.

### La Nueva Estructura

```
tasks_sergio/
├── __init__.py
├── __manifest__.py
├── demo/
│   └── demo.xml
├── models/
│   ├── __init__.py
│   ├── task.py
│   ├── sprint.py
│   └── technology.py
├── security/
│   └── ir.access.csv
└── views/
    ├── task_views.xml
    ├── sprint_views.xml
    ├── technology_views.xml
    └── menus.xml
```

### Paso a Paso

**1. Un fichero por modelo en `models/`**

Crea `task.py`, `sprint.py` y `technology.py`, y mueve a cada uno su clase. Cada fichero lleva **sus propios imports**, solo los que usa:

- `task.py`: `from odoo import api, fields, models` (usa `@api.depends`)
- `sprint.py`: además, `from datetime import timedelta`
- `technology.py`: `from odoo import fields, models` (no tiene computados)

!!! info "Los modelos no se importan entre sí"
    Aunque `Task` tiene un `Many2one` a `Sprint`, en `task.py` **no hay que importar** `sprint.py`. Las relaciones se indican con el **nombre del modelo en texto** (`'tasks_sergio.sprint'`), y Odoo las resuelve cuando ha cargado todos los modelos.

**2. Actualiza `models/__init__.py`** para importar los tres ficheros nuevos:

```python
from . import task
from . import sprint
from . import technology
```

**3. Borra `models/models.py`**, ya que su contenido está repartido.

**4. Un fichero de vistas por modelo en `views/`**

Crea `task_views.xml`, `sprint_views.xml` y `technology_views.xml`. Cada uno lleva las **vistas y la acción** de su modelo. Todos empiezan y terminan igual:

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
  <!-- vistas y acción del modelo -->
</odoo>
```

**5. Crea `views/menus.xml`** y mueve allí **todos** los `<menuitem>`.

**6. Borra `views/views.xml`.**

**7. Actualiza la lista `data` del `__manifest__.py`**:

```python
'data': [
    'security/ir.access.csv',
    'views/task_views.xml',
    'views/sprint_views.xml',
    'views/technology_views.xml',
    'views/menus.xml',
],
```

!!! warning "El orden del manifest importa"
    Odoo carga los ficheros de `data` **en el orden en que aparecen**. Los menús usan las acciones (`action="task_action"`), así que `menus.xml` tiene que ir **después** de los ficheros que definen esas acciones. Por eso lo ponemos **el último**.

    Ojo: si te equivocas en el orden, puede que **en tu base de datos funcione igualmente**, porque las acciones ya existían de antes. Pero al instalar el módulo en otra base de datos (por ejemplo, en el ordenador de tu profesor) fallará con el error `External ID not found` (ver la tabla de errores típicos).

**8. Limpieza: borramos lo que generó el scaffold y no usamos**

El comando `scaffold` creó algunos ficheros que en nuestro proyecto no utilizamos. Aprovechamos para borrarlos:

- La carpeta **`controllers/`**: los controladores definen **rutas web propias** (URLs como `/tasks_sergio/...`) que responden a peticiones HTTP. Se usan en módulos que publican páginas web o una API para que otras aplicaciones se conecten (por ejemplo, una app móvil que consulta las tareas). Nuestro módulo solo usa la interfaz de Odoo, así que no los necesita.
- El fichero **`views/templates.xml`**: contiene plantillas **QWeb**, que generan páginas HTML para la web pública o documentos como informes PDF. Tampoco lo usamos (ni siquiera está en el manifest).

Al borrar `controllers/`, quita también su línea del `__init__.py` **raíz** del módulo, que queda así:

```python
from . import models
```

La carpeta **`demo/` la mantenemos**: la usaremos más adelante para los datos de demostración.

**9. Actualiza el módulo** y comprueba que todo funciona exactamente igual que antes.

### Errores Típicos al Reorganizar

| Error | Causa | Solución |
|---|---|---|
| `ValueError: External ID not found in the system: tasks_sergio.task_action` (dentro de un `ParseError` de `menus.xml`), normalmente al instalar en otra base de datos | `menus.xml` está en el manifest **antes** que el fichero que define la acción | Pon `menus.xml` el último en `data` |
| `AssertionError: Field tasks_sergio.task.technology_ids with unknown comodel_name 'tasks_sergio.technology'` | Falta el import del fichero del modelo en `models/__init__.py` | Añade `from . import technology` |
| `ImportError: cannot import name 'controllers' from partially initialized module ...` | Has borrado la carpeta `controllers/` pero no su import | Quita `from . import controllers` del `__init__.py` raíz |
| El módulo no aparece o no carga ningún modelo | Fichero `__init__.py` mal nombrado (por ejemplo, `__init__py`, sin el punto) | Revisa el nombre exacto: dos guiones bajos, `init`, dos guiones bajos, `.py` |

??? note "Código completo reorganizado"
    **`__manifest__.py`**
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
        'sequence': 1,
        'depends': ['base'],
        'data': [
            'security/ir.access.csv',
            'views/task_views.xml',
            'views/sprint_views.xml',
            'views/technology_views.xml',
            'views/menus.xml',
        ],
    }
    ```

    **`__init__.py`** (raíz)
    ```python
    from . import models
    ```

    **`models/__init__.py`**
    ```python
    from . import task
    from . import sprint
    from . import technology
    ```

    **`models/task.py`**
    ```python
    from odoo import api, fields, models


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

        code = fields.Char(
            string="Código",
            compute="_compute_code",
            help="Código generado automáticamente a partir del sprint")

        @api.depends('sprint_id.name')
        def _compute_code(self):
            for task in self:
                if not task._origin.id:
                    task.code = False
                elif not task.sprint_id:
                    task.code = "TSK_" + str(task._origin.id)
                else:
                    task.code = task.sprint_id.name.upper() + "_" + str(task._origin.id)
    ```

    **`models/sprint.py`**
    ```python
    from datetime import timedelta

    from odoo import api, fields, models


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

        duration = fields.Integer(
            string="Duración (días)",
            help="Número de días que dura el sprint")

        end_date = fields.Datetime(
            string="Fecha de fin",
            compute="_compute_end_date",
            store=True,
            help="Se calcula sumando la duración a la fecha de inicio")

        task_ids = fields.One2many(
            'tasks_sergio.task',
            'sprint_id',
            string="Tareas del sprint")

        @api.depends('start_date', 'duration')
        def _compute_end_date(self):
            for sprint in self:
                if sprint.start_date and sprint.duration > 0:
                    sprint.end_date = sprint.start_date + timedelta(days=sprint.duration)
                else:
                    sprint.end_date = sprint.start_date
    ```

    **`models/technology.py`**
    ```python
    from odoo import fields, models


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

    **`views/task_views.xml`**
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <odoo>
      <!-- ==================== TAREAS ==================== -->
      <record model="ir.ui.view" id="task_view_list">
        <field name="name">tasks_sergio.task.list</field>
        <field name="model">tasks_sergio.task</field>
        <field name="arch" type="xml">
          <list>
            <field name="code"/>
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
                <field name="code"/>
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
    </odoo>
    ```

    **`views/sprint_views.xml`**
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <odoo>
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
                <field name="duration"/>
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
    </odoo>
    ```

    **`views/technology_views.xml`**
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <odoo>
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
    </odoo>
    ```

    **`views/menus.xml`**
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <odoo>
      <!-- ==================== MENÚS ==================== -->
      <menuitem name="Tareas Sergio" id="menu_root" sequence="1"/>
      <menuitem name="Gestión" id="menu_management" parent="menu_root"/>
      <menuitem name="Tareas" id="menu_tasks" parent="menu_management"
                action="task_action" sequence="10"/>
      <menuitem name="Sprints" id="menu_sprints" parent="menu_management"
                action="sprint_action" sequence="20"/>
      <menuitem name="Tecnologías" id="menu_technologies" parent="menu_management"
                action="technology_action" sequence="30"/>
    </odoo>
    ```

!!! tip "A partir de ahora"
    Cada vez que creemos un **modelo nuevo**, haremos siempre lo mismo:

    1. Un fichero `models/<modelo>.py` y su import en `models/__init__.py`
    2. Su línea de permisos en `security/ir.access.csv`
    3. Un fichero `views/<modelo>_views.xml` con sus vistas y su acción, en el manifest **antes** de `menus.xml`
    4. Su `<menuitem>` en `views/menus.xml`

---

## 🧩 Tu Turno: Gestor de Cocina

Ahora vas a añadir campos computados al proyecto de cocina y, al terminar, a reorganizarlo igual que el ejemplo.

### Objetivos y Contexto

Añadirás tres campos computados al modelo **Plato** y uno al modelo **Menú**:

1. **Código del plato** (sin almacenar)
2. **Precio con IVA** (sin almacenar)
3. **Precio final** con descuento (almacenado)
4. **Precio total del menú** (almacenado)

En **todos** los campos computados usa `@api.depends` con los campos de los que depende el cálculo, como hemos visto en el ejemplo.

### Pasos a Realizar

1. **Código del plato (sin almacenar)**

    En el modelo Plato, crea un campo `code` de tipo `Char` con `compute="_compute_code"`:

    - Si el plato no tiene categoría: `PLT_<id>`
    - Si tiene categoría: las 3 primeras letras de la categoría en mayúsculas + `_<id>` (por ejemplo, `PRI_12` para la categoría "Principales")
    - Si el plato todavía no se ha guardado: vacío

    Pistas:

    - Recorre `self` con un `for`
    - `dish.category_id.name[:3].upper()` devuelve las 3 primeras letras del nombre de la categoría en mayúsculas
    - Usa `dish._origin.id` como en el ejemplo de las tareas
    - Decorador: `@api.depends('category_id.name')`

2. **Precio con IVA (sin almacenar)**

    Crea un campo `price_with_vat` de tipo `Float` con `compute="_compute_price_with_vat"`, que calcule el precio con un IVA del 10 % (multiplica por 1.10).

3. **Campo descuento**

    Añade un campo **normal** (no computado) `discount` de tipo `Float` con `string="Descuento (%)"`. Lo rellenará el usuario.

4. **Precio final (almacenado)**

    Crea un campo `final_price` de tipo `Float` que:

    - Sea computado y se guarde en la base de datos (`store=True`)
    - Dependa de `price` y `discount`
    - Aplique el descuento al precio: `precio * (1 - descuento / 100.0)`. Si el descuento es 0, el precio final es igual al precio

5. **Precio total del menú (almacenado)**

    En el modelo Menú, crea un campo `total_price` de tipo `Float`, computado y almacenado, que sume el `final_price` de todos los platos del menú.

    Pistas:

    - Los platos del menú están en `dish_ids`, que es una relación **Many2many**
    - El total debe recalcularse cuando se añaden o quitan platos **y** cuando cambia el precio final de alguno: `@api.depends('dish_ids.final_price')`

    !!! tip "Sumar los precios de los platos"

        ```python
        # mapped() extrae el valor de un campo de todos los registros
        # y sum() suma la lista resultante
        prices = menu.dish_ids.mapped('final_price')
        menu.total_price = sum(prices)
        ```

6. **Actualizar las vistas**

    - Lista de Platos: añade `code`, `price_with_vat` y `final_price`
    - Formulario de Plato: añade `code` y organiza los campos de precio (`price`, `price_with_vat`, `discount`, `final_price`)
    - Formulario de Menú: añade `total_price`

    Actualiza el módulo y prueba los cálculos (ver datos de prueba más abajo).

7. **Reorganizar el proyecto**

    Cuando los computados funcionen, reorganiza `kitchen_tunombre` siguiendo los mismos pasos que el ejemplo:

    - `models/`: `dish.py`, `category.py`, `menu.py`, `ingredient.py`
    - `views/`: `dish_views.xml`, `category_views.xml`, `menu_views.xml`, `ingredient_views.xml` y `menus.xml` (el último en el manifest)
    - Borra `models/models.py`, `views/views.xml`, `views/templates.xml` y la carpeta `controllers/` (y su import)
    - Actualiza el módulo y comprueba que todo funciona igual que antes

### Verificaciones y Resultado Esperado

Comprueba que:

- El código del plato se genera según su categoría, y cambia al momento si cambias la categoría en el formulario
- El precio con IVA es el 110 % del precio (y no se almacena en la BD)
- El precio final aplica el descuento (y sí se almacena en la BD)
- El precio total del menú suma el precio final de sus platos
- Al cambiar el descuento de un plato, cambia el precio total de los menús en los que está
- Al añadir o quitar platos de un menú, cambia su precio total
- Después de reorganizar, todo funciona igual que antes y `menus.xml` es el último fichero del manifest

!!!example "Datos de prueba"

    **Categorías**: Principales, Entrantes

    **Plato 1**: Pizza Margarita

    - Categoría: Principales
    - Precio: 10 €
    - Descuento: 10 %
    - Código esperado: `PRI_<id>`
    - Precio con IVA: 11 €
    - Precio final: 9 €

    **Plato 2**: Ensalada César

    - Categoría: Entrantes
    - Precio: 8 €
    - Descuento: 0 %
    - Código esperado: `ENT_<id>`
    - Precio con IVA: 8,80 €
    - Precio final: 8 €

    **Plato 3**: Pan

    - Sin categoría
    - Precio: 2 €
    - Código esperado: `PLT_<id>`

    **Menú del Día** (con Pizza Margarita y Ensalada César):

    - Precio total esperado: 17 € (9 + 8)
    - Si pones un 50 % de descuento a la Ensalada César: 13 € (9 + 4)
    - Si además añades el Pan al menú: 15 € (9 + 4 + 2)

!!!question "Preguntas para Reflexionar"

    1. ¿Por qué `price_with_vat` no necesita guardarse en la base de datos y `final_price` sí puede interesar guardarlo?
    2. ¿Qué pasaría con `total_price` si en el decorador pusieras solo `@api.depends('dish_ids')`? Pruébalo cambiando el descuento de un plato.
    3. ¿Por qué el código del plato está vacío mientras no lo guardas?
    4. Después de reorganizar, ¿en qué fichero tendrías que trabajar para añadir un campo nuevo a los menús? ¿Y para cambiar su formulario?

## Enlaces de interés

- [Documentación oficial: Campos computados en la referencia del ORM (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#computed-fields)
- [Documentación oficial: Server framework 101 - Computed Fields And Onchanges (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/08_compute_onchange.html)
- [Documentación oficial: Server framework 101 - Finally, Some UI To Play With (orden de carga de ficheros y menús en un fichero aparte) (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/05_firstui.html)
- [Documentación oficial: Coding guidelines - estructura de un módulo (Odoo 20)](https://www.odoo.com/documentation/20.0/contributing/development/coding_guidelines.html)
- [Documentación de Python: timedelta](https://docs.python.org/3/library/datetime.html#timedelta-objects)
