---
title: Campos computados relacionales
description: Campos computados Many2one y Many2many, y campos related, en Odoo 20
---

# Campos Computados Relacionales

En el apartado *Campos Computados* creamos campos computados que calculaban **un número, un texto o una fecha** (el código de la tarea, la fecha de fin del sprint...). Ahora vamos un paso más allá: campos cuyo valor es **una relación con otro modelo**, calculada automáticamente a partir de otros datos.

En este apartado veremos tres herramientas:

- **Campo computado Many2one**: Odoo elige automáticamente *un* registro relacionado (por ejemplo, el sprint en curso del proyecto de la tarea)
- **Campo computado Many2many**: Odoo reúne automáticamente *varios* registros relacionados (por ejemplo, todas las tecnologías que se usan en un proyecto)
- **Campo related**: muestra un campo de un modelo relacionado **sin escribir código** (por ejemplo, la fecha de fin del sprint de la tarea)

!!! note "Consulta rápida"
    Tienes un resumen de campos computados y related en la chuleta [R1. Campos y modelos](r1_campos_modelos.md).

## Contexto: Ampliación del Modelo

Hasta ahora, nuestro módulo tiene:

| Modelo | Relaciones |
|---|---|
| **Tarea** | Many2one con Sprint, Many2many con Tecnología |
| **Sprint** | One2many con Tareas |
| **Tecnología** | Many2many con Tareas |

!!! note "Metodología ágil Scrum"
    En **Scrum**, un **proyecto** se organiza en ciclos cortos llamados **sprints** (normalmente de 1 a 4 semanas). En cada sprint, el equipo realiza un conjunto de **tareas** que entregan una parte funcional del producto.

    En Scrum real, las tareas suelen agruparse además en **historias de usuario** (funcionalidades vistas desde el usuario). En nuestro módulo **no las vamos a crear** para no añadir un modelo más: las tareas pertenecerán directamente al proyecto. Si te interesa, es una buena ampliación para tu proyecto final.

    Más info: [Flowlu: Guía para proyectos ágiles](https://www.flowlu.com/es/blog/project-management/agile-planning-step-by-step-guide-for-agile-projects-and-sprints/)

Vamos a añadir el modelo **Proyecto**. Las relaciones quedarán así:

```text
PROYECTO (1)
   ├──< SPRINTS (N)        un proyecto se divide en varios sprints
   └──< TAREAS (N)         un proyecto tiene muchas tareas
           ├── SPRINT      calculado: el sprint en curso de su proyecto
           └──< TECNOLOGÍAS (M:N)
```

## Paso 1: El Modelo Proyecto

### Crear `models/project.py`

Como desde el apartado *Campos Computados* tenemos **un fichero por modelo**, creamos `models/project.py`:

```python
from odoo import api, fields, models


class Project(models.Model):
    _name = 'tasks_sergio.project'
    _description = 'Proyecto de desarrollo'

    name = fields.Char(
        string="Nombre",
        required=True,
        help="Nombre del proyecto")

    description = fields.Text(
        string="Descripción",
        help="Descripción del proyecto")

    sprint_ids = fields.One2many(
        'tasks_sergio.sprint',
        'project_id',
        string="Sprints")

    task_ids = fields.One2many(
        'tasks_sergio.task',
        'project_id',
        string="Tareas")
```

### Añadir el Proyecto al Sprint y a la Tarea

Los dos One2many anteriores necesitan su Many2one inverso, llamado `project_id`, en cada modelo.

En `models/sprint.py`, antes de `task_ids`:

```python
    project_id = fields.Many2one(
        'tasks_sergio.project',
        string="Proyecto",
        help="Proyecto al que pertenece el sprint")
```

En `models/task.py`, antes de `sprint_id`:

```python
    project_id = fields.Many2one(
        'tasks_sergio.project',
        string="Proyecto",
        help="Proyecto al que pertenece esta tarea")
```

!!! tip "Recuerda: relación One2many"
    El segundo parámetro de un One2many es el **nombre del campo Many2one** en el otro modelo:
    ```python
    # En Proyecto
    sprint_ids = fields.One2many('tasks_sergio.sprint', 'project_id', ...)
    # Significa: en tasks_sergio.sprint, busca el campo 'project_id'
    ```
    Si ese campo no existe, el módulo no carga.

### Registrar el Modelo

Un modelo nuevo necesita lo mismo que en el apartado *Campos Computados* al reorganizar el proyecto. Intenta hacerlo sin mirar:

1. Importarlo en `models/__init__.py`
2. Darle permisos en `security/ir.access.csv`
3. Crear sus vistas y su acción en `views/project_views.xml`
4. Añadir su menú en `views/menus.xml`
5. Añadir `views/project_views.xml` al manifest, **antes** de `views/menus.xml`

??? example "Solución: `models/__init__.py`"
    ```python
    from . import project
    from . import task
    from . import sprint
    from . import technology
    ```

??? example "Solución: línea nueva en `security/ir.access.csv`"
    ```csv
    access_project_user,tasks_sergio.project user,tasks_sergio.project,base.group_user,crud,
    ```

??? example "Solución: `views/project_views.xml`"
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <odoo>
      <!-- ==================== PROYECTOS ==================== -->
      <record model="ir.ui.view" id="project_view_list">
        <field name="name">tasks_sergio.project.list</field>
        <field name="model">tasks_sergio.project</field>
        <field name="arch" type="xml">
          <list>
            <field name="name"/>
            <field name="description"/>
          </list>
        </field>
      </record>

      <record model="ir.ui.view" id="project_view_form">
        <field name="name">tasks_sergio.project.form</field>
        <field name="model">tasks_sergio.project</field>
        <field name="arch" type="xml">
          <form>
            <sheet>
              <group>
                <field name="name"/>
                <field name="description"/>
              </group>
              <field name="sprint_ids"/>
              <field name="task_ids"/>
            </sheet>
          </form>
        </field>
      </record>

      <record model="ir.actions.act_window" id="project_action">
        <field name="name">Proyectos</field>
        <field name="res_model">tasks_sergio.project</field>
        <field name="view_mode">list,form</field>
      </record>
    </odoo>
    ```

??? example "Solución: menú en `views/menus.xml` y manifest"
    En `views/menus.xml`, el menú Proyectos va el primero dentro de Gestión (`sequence="5"`):
    ```xml
    <menuitem name="Proyectos" id="menu_projects" parent="menu_management"
              action="project_action" sequence="5"/>
    ```

    En `__manifest__.py`:
    ```python
    'data': [
        'security/ir.access.csv',
        'views/project_views.xml',
        'views/task_views.xml',
        'views/sprint_views.xml',
        'views/technology_views.xml',
        'views/menus.xml',
    ],
    ```

Añade también `project_id` a las vistas de **Sprint** (lista y formulario) y de **Tarea** (lista y formulario, justo antes de `sprint_id`).

Como hay un **modelo nuevo**, actualiza el módulo: **Aplicaciones → ⋮ → Actualizar**.

### Verificación

1. Crea dos proyectos, por ejemplo **Tienda web** y **App móvil**
2. Asigna a cada proyecto al menos un sprint **en curso** (que haya empezado y todavía no haya terminado)
3. Abre un proyecto: deben aparecer sus sprints

## Campo Computado Many2one

### El Objetivo

En el apartado *Validaciones y Valores por Defecto* pusimos al sprint de la tarea un **valor por defecto**: el sprint en curso. Tenía dos limitaciones:

- Buscaba el sprint en curso **de cualquier proyecto**: ahora que hay varios proyectos, eso ya no vale
- Solo se aplicaba **al crear** la tarea: si después cambiamos la tarea de proyecto, el sprint no cambia

Queremos que el sprint de la tarea se **calcule** a partir de su proyecto: el sprint del proyecto que esté en curso ahora mismo. Y que se **recalcule** cada vez que cambiemos el proyecto de la tarea.

### Implementación

En `models/task.py`:

1. **Borra** el método `_default_sprint` y el `default=_default_sprint` del campo `sprint_id`: el cálculo lo sustituye
2. Convierte `sprint_id` en un campo computado
3. Añade el método `_compute_sprint_id`

```python
    sprint_id = fields.Many2one(
        'tasks_sergio.sprint',
        string="Sprint",
        ondelete='set null',
        compute="_compute_sprint_id",
        store=True,
        readonly=False,
        help="Se propone el sprint en curso del proyecto; se puede cambiar a mano")

    ...

    @api.depends('project_id')
    def _compute_sprint_id(self):
        now = fields.Datetime.now()
        for task in self:
            if not task.project_id:
                task.sprint_id = False
                continue
            sprint = self.env['tasks_sergio.sprint'].search(
                [('project_id', '=', task.project_id.id),
                 ('start_date', '<=', now),
                 ('end_date', '>=', now)],
                order='start_date', limit=1)
            if not sprint:
                _logger.warning("El proyecto %s no tiene ningún sprint en curso",
                                task.project_id.name)
            task.sprint_id = sprint
```

!!! note "Explicación del código"

    **1. Las opciones del campo**

    | Opción | Para qué |
    |---|---|
    | `compute="_compute_sprint_id"` | El valor lo calcula este método |
    | `store=True` | Se guarda en la base de datos. **Es obligatorio aquí**: el One2many `task_ids` del sprint necesita que `sprint_id` esté guardado para poder buscar las tareas de cada sprint |
    | `readonly=False` | Un campo computado es de solo lectura por defecto. Con `readonly=False`, Odoo **propone** el sprint pero el usuario lo puede **cambiar a mano** (por ejemplo, para planificar una tarea en el sprint siguiente) |

    **2. Las dependencias**: `@api.depends('project_id')` hace que el sprint se recalcule cada vez que cambia el proyecto de la tarea, también mientras editamos el formulario, sin guardar.

    **3. La búsqueda**: `self.env['tasks_sergio.sprint'].search(...)` busca en otro modelo, como hicimos en el apartado anterior con el valor por defecto. El dominio tiene tres condiciones, que se cumplen todas a la vez (*y*): que el sprint sea del proyecto de la tarea, que haya empezado y que no haya terminado. Con `limit=1` nos quedamos con uno solo, porque un Many2one guarda un único registro.

    **4. Asignar en todos los casos**: como vimos en el apartado *Campos Computados*, el método debe dar valor al campo **siempre**. Si la tarea no tiene proyecto, ponemos `False`; si `search` no encuentra nada, devuelve un recordset vacío y el sprint queda vacío. En ese caso, además, dejamos un aviso en el log, como en el apartado anterior.

!!! warning "Las tareas que ya tenías conservan su sprint"
    Igual que vimos en el apartado *Campos Computados*, al convertir un campo guardado en computado, **los registros existentes no se recalculan** al actualizar el módulo: tus tareas antiguas mantienen el sprint que tenían. El cálculo se aplica a las tareas nuevas y a las que cambien de proyecto.

!!! tip "El orden de los cálculos"
    El código de la tarea (`code`, del apartado *Campos Computados*) depende de `sprint_id.name`, y `sprint_id` depende ahora de `project_id`. Odoo encadena los cálculos solo: al cambiar el proyecto, se recalcula el sprint y, después, el código.

Actualiza el módulo (el campo ha cambiado de definición).

### Verificación

1. Crea una tarea y elige el proyecto **Tienda web**: sin guardar, el sprint debe rellenarse con el sprint en curso de ese proyecto
2. Cambia el proyecto a **App móvil**: el sprint debe cambiar
3. Cambia el sprint a mano y guarda: se mantiene el que has elegido
4. Crea un proyecto sin sprints y asígnalo a una tarea: el sprint queda vacío y en el log aparece el aviso

```bash
docker logs -f odoo_sergio 2>&1 | grep tasks_sergio
```

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/19_EjemploSprintComputado.png){ width="75%" }
  <figcaption>El sprint se calcula a partir del proyecto</figcaption>
</figure>

## Campo Computado Many2many

### El Objetivo

En el formulario de un proyecto queremos ver **todas las tecnologías** que se usan en sus tareas, sin repetir y siempre actualizadas.

### Implementación

En `models/project.py`:

```python
    technology_ids = fields.Many2many(
        'tasks_sergio.technology',
        string="Tecnologías utilizadas",
        compute="_compute_technology_ids",
        help="Tecnologías de todas las tareas del proyecto")

    @api.depends('task_ids.technology_ids')
    def _compute_technology_ids(self):
        for project in self:
            technologies = self.env['tasks_sergio.technology']
            for task in project.task_ids:
                technologies = technologies | task.technology_ids
            project.technology_ids = technologies
```

Y en el formulario del proyecto (`views/project_views.xml`), dentro del `<group>`:

```xml
<field name="technology_ids" widget="many2many_tags"/>
```

!!! note "Explicación del código"

    **1. Recordset vacío**: `self.env['tasks_sergio.technology']` es un recordset **vacío** del modelo Tecnología. Es el punto de partida, igual que empezar una suma en 0.

    **2. Unir recordsets con `|`**: el operador `|` une dos recordsets **sin repetir** registros. En cada vuelta del bucle añadimos las tecnologías de una tarea.

    **3. Dependencias con punto**: `@api.depends('task_ids.technology_ids')` recalcula el campo cuando se añade o quita una tarea del proyecto **y** cuando cambian las tecnologías de alguna de sus tareas.

    **4. Sin `store=True`**: el campo se calcula cada vez que se muestra. No lo necesitamos para buscar ni para filtrar, así que no hace falta guardarlo.

!!! warning "`+` no es lo mismo que `|`"
    En ejemplos antiguos verás `technologies = technologies + task.technology_ids`. El operador `+` **concatena** y conserva los repetidos (Python + Java + Java...). En este campo no se nota porque un Many2many no guarda repetidos, pero si usas el resultado en un bucle o lo cuentas, tendrás duplicados. Para unir sin repetir, usa `|`.

??? tip "Ampliación: la versión corta"
    Odoo permite recorrer relaciones directamente sobre un recordset: `project.task_ids.technology_ids` devuelve las tecnologías de **todas** las tareas, ya sin repetir. El método se podría escribir así:
    ```python
    @api.depends('task_ids.technology_ids')
    def _compute_technology_ids(self):
        for project in self:
            project.technology_ids = project.task_ids.technology_ids
    ```
    En los apuntes usamos el bucle porque se ve paso a paso lo que ocurre, pero las dos versiones hacen lo mismo.

Actualiza el módulo (campo nuevo).

### Verificación

1. Asigna tecnologías distintas a dos tareas del mismo proyecto, alguna repetida
2. Abre el proyecto: deben aparecer todas, **sin repetir**
3. Quita una tecnología de una tarea y vuelve al proyecto: debe desaparecer (si ninguna otra tarea la usa)

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/20_EjemploProyectoTecnologias.png){ width="75%" }
  <figcaption>Tecnologías de todas las tareas del proyecto</figcaption>
</figure>

## Campos Related

A veces solo queremos **mostrar** un dato que ya existe en un modelo relacionado, sin calcular nada. Por ejemplo, en la tarea queremos ver **cuándo termina su sprint**, para saber el plazo que tenemos. Ese dato está en el sprint (`end_date`), y la tarea llega a él a través de `sprint_id`.

La solución es un **campo related**. En `models/task.py`:

```python
    sprint_end_date = fields.Datetime(
        string="Fin del sprint",
        related='sprint_id.end_date',
        help="Fecha de fin del sprint de la tarea")
```

Y en el formulario de la tarea, justo después de `sprint_id`:

```xml
<field name="sprint_end_date"/>
```

La sintaxis es siempre igual: `related='campo_relacion.campo_destino'`. El campo related debe ser **del mismo tipo** que el campo destino (aquí, `Datetime`).

**Por defecto, un campo related:**

- **No se guarda** en la base de datos: no duplica datos
- Es de **solo lectura**: para cambiar la fecha hay que cambiar el sprint
- Se **actualiza solo**: si cambias la duración del sprint, la tarea muestra la nueva fecha de fin
- **No necesita** ningún método Python

!!! warning "No se puede encadenar a través de un One2many o Many2many"
    Un related sigue relaciones **Many2one** (un solo registro en cada paso). Algo como `related='task_ids.technology_ids'` **no funciona**, porque hay muchas tareas y Odoo no sabe cuál elegir. Para reunir datos de muchos registros, usa un **campo computado Many2many**, como el de las tecnologías del proyecto.

Actualiza el módulo (campo nuevo).

### Verificación

1. Abre una tarea con sprint: debe aparecer la fecha de fin del sprint, sin poder editarla
2. Cambia la duración de ese sprint y vuelve a la tarea: la fecha de fin ha cambiado

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/17_EjemploTarelaRelatedProyecto.png){ width="75%" }
  <figcaption>Campo related mostrando la fecha de fin del sprint</figcaption>
</figure>

## Resumen

| Tipo | ¿Se guarda? | ¿Requiere código? | ¿Editable? | Ejemplo |
|---|---|---|---|---|
| **Relacional simple** | Sí | No | Sí | `project_id`: el usuario elige el proyecto |
| **Computado Many2one** | Opcional (`store=True`) | Sí | Solo con `readonly=False` | `sprint_id`: el sprint en curso del proyecto |
| **Computado Many2many** | Opcional | Sí | No | `technology_ids` del proyecto |
| **Related** | No (por defecto) | No | No (por defecto) | `sprint_end_date`: fin del sprint de la tarea |

!!! tip "Buenas prácticas"
    - **Dependencias completas**: si el cálculo usa un campo de otro modelo, ponlo con punto en `@api.depends` (`'task_ids.technology_ids'`, no solo `'task_ids'`)
    - **Asigna siempre un valor**, en todos los casos (`False` o un recordset vacío si no hay nada)
    - **Comprueba que la relación existe** antes de usarla (`if not task.project_id:`)
    - **`limit=1`** cuando busques un solo registro para un Many2one
    - **Une recordsets con `|`**, no con `+`
    - **`store=True` solo si lo necesitas**: para buscar, filtrar, ordenar o porque un One2many depende del campo
    - **Si solo quieres mostrar un dato**, usa `related` antes que un computado

??? note "Código completo de la sesión"
    **`models/project.py`**
    ```python
    from odoo import api, fields, models


    class Project(models.Model):
        _name = 'tasks_sergio.project'
        _description = 'Proyecto de desarrollo'

        name = fields.Char(
            string="Nombre",
            required=True,
            help="Nombre del proyecto")

        description = fields.Text(
            string="Descripción",
            help="Descripción del proyecto")

        sprint_ids = fields.One2many(
            'tasks_sergio.sprint',
            'project_id',
            string="Sprints")

        task_ids = fields.One2many(
            'tasks_sergio.task',
            'project_id',
            string="Tareas")

        technology_ids = fields.Many2many(
            'tasks_sergio.technology',
            string="Tecnologías utilizadas",
            compute="_compute_technology_ids",
            help="Tecnologías de todas las tareas del proyecto")

        @api.depends('task_ids.technology_ids')
        def _compute_technology_ids(self):
            for project in self:
                technologies = self.env['tasks_sergio.technology']
                for task in project.task_ids:
                    technologies = technologies | task.technology_ids
                project.technology_ids = technologies
    ```

    **`models/task.py`**
    ```python
    import logging

    from odoo import api, fields, models
    from odoo.exceptions import ValidationError

    _logger = logging.getLogger(__name__)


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
            default=fields.Datetime.now,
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
            default='medium',
            help="Prioridad de la tarea")

        project_id = fields.Many2one(
            'tasks_sergio.project',
            string="Proyecto",
            help="Proyecto al que pertenece esta tarea")

        sprint_id = fields.Many2one(
            'tasks_sergio.sprint',
            string="Sprint",
            ondelete='set null',
            compute="_compute_sprint_id",
            store=True,
            readonly=False,
            help="Se propone el sprint en curso del proyecto; se puede cambiar a mano")

        sprint_end_date = fields.Datetime(
            string="Fin del sprint",
            related='sprint_id.end_date',
            help="Fecha de fin del sprint de la tarea")

        technology_ids = fields.Many2many(
            'tasks_sergio.technology',
            string="Tecnologías",
            help="Tecnologías que se usan en esta tarea")

        user_id = fields.Many2one(
            'res.users',
            string="Responsable",
            default=lambda self: self.env.user,
            help="Persona responsable de la tarea")

        code = fields.Char(
            string="Código",
            compute="_compute_code",
            help="Código generado automáticamente a partir del sprint")

        @api.depends('project_id')
        def _compute_sprint_id(self):
            now = fields.Datetime.now()
            for task in self:
                if not task.project_id:
                    task.sprint_id = False
                    continue
                sprint = self.env['tasks_sergio.sprint'].search(
                    [('project_id', '=', task.project_id.id),
                     ('start_date', '<=', now),
                     ('end_date', '>=', now)],
                    order='start_date', limit=1)
                if not sprint:
                    _logger.warning("El proyecto %s no tiene ningún sprint en curso",
                                    task.project_id.name)
                task.sprint_id = sprint

        @api.depends('sprint_id.name')
        def _compute_code(self):
            for task in self:
                if not task._origin.id:
                    task.code = False
                elif not task.sprint_id:
                    task.code = "TSK_" + str(task._origin.id)
                else:
                    task.code = task.sprint_id.name.upper() + "_" + str(task._origin.id)

        @api.constrains('start_date', 'end_date')
        def _check_dates(self):
            for task in self:
                if task.end_date and task.end_date < task.start_date:
                    raise ValidationError(
                        "La fecha de fin de la tarea no puede ser anterior a la de inicio.")
    ```

    **`models/sprint.py`**
    ```python
    from datetime import timedelta

    from odoo import api, fields, models
    from odoo.exceptions import ValidationError


    class Sprint(models.Model):
        _name = 'tasks_sergio.sprint'
        _description = 'Sprint de un proyecto'

        _name_unique = models.Constraint(
            'UNIQUE(name)',
            "Ya existe un sprint con ese nombre.")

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
            default=14,
            help="Número de días que dura el sprint")

        end_date = fields.Datetime(
            string="Fecha de fin",
            compute="_compute_end_date",
            store=True,
            help="Se calcula sumando la duración a la fecha de inicio")

        project_id = fields.Many2one(
            'tasks_sergio.project',
            string="Proyecto",
            help="Proyecto al que pertenece el sprint")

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

        @api.constrains('duration')
        def _check_duration(self):
            for sprint in self:
                if sprint.duration < 1 or sprint.duration > 30:
                    raise ValidationError(
                        "La duración del sprint debe estar entre 1 y 30 días.")
    ```

    **`models/__init__.py`**
    ```python
    from . import project
    from . import task
    from . import sprint
    from . import technology
    ```

    **`security/ir.access.csv`**
    ```csv
    id,name,model_id,group_id/id,operation,domain
    access_task_user,tasks_sergio.task user,tasks_sergio.task,base.group_user,crud,
    access_sprint_user,tasks_sergio.sprint user,tasks_sergio.sprint,base.group_user,crud,
    access_technology_user,tasks_sergio.technology user,tasks_sergio.technology,base.group_user,crud,
    access_project_user,tasks_sergio.project user,tasks_sergio.project,base.group_user,crud,
    ```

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
            'views/project_views.xml',
            'views/task_views.xml',
            'views/sprint_views.xml',
            'views/technology_views.xml',
            'views/menus.xml',
        ],
    }
    ```

    **`views/project_views.xml`**
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <odoo>
      <!-- ==================== PROYECTOS ==================== -->
      <record model="ir.ui.view" id="project_view_list">
        <field name="name">tasks_sergio.project.list</field>
        <field name="model">tasks_sergio.project</field>
        <field name="arch" type="xml">
          <list>
            <field name="name"/>
            <field name="description"/>
          </list>
        </field>
      </record>

      <record model="ir.ui.view" id="project_view_form">
        <field name="name">tasks_sergio.project.form</field>
        <field name="model">tasks_sergio.project</field>
        <field name="arch" type="xml">
          <form>
            <sheet>
              <group>
                <field name="name"/>
                <field name="description"/>
                <field name="technology_ids" widget="many2many_tags"/>
              </group>
              <field name="sprint_ids"/>
              <field name="task_ids"/>
            </sheet>
          </form>
        </field>
      </record>

      <record model="ir.actions.act_window" id="project_action">
        <field name="name">Proyectos</field>
        <field name="res_model">tasks_sergio.project</field>
        <field name="view_mode">list,form</field>
      </record>
    </odoo>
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
            <field name="project_id"/>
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
                <field name="project_id"/>
                <field name="sprint_id"/>
                <field name="sprint_end_date"/>
                <field name="user_id"/>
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
            <field name="project_id"/>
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
                <field name="project_id"/>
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

    **`views/menus.xml`**
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <odoo>
      <!-- ==================== MENÚS ==================== -->
      <menuitem name="Tareas Sergio" id="menu_root" sequence="1"/>
      <menuitem name="Gestión" id="menu_management" parent="menu_root"/>
      <menuitem name="Proyectos" id="menu_projects" parent="menu_management"
                action="project_action" sequence="5"/>
      <menuitem name="Tareas" id="menu_tasks" parent="menu_management"
                action="task_action" sequence="10"/>
      <menuitem name="Sprints" id="menu_sprints" parent="menu_management"
                action="sprint_action" sequence="20"/>
      <menuitem name="Tecnologías" id="menu_technologies" parent="menu_management"
                action="technology_action" sequence="30"/>
    </odoo>
    ```

---

## 🧩 Tu Turno: Gestor de Cocina

Ahora vas a añadir **chefs** al proyecto de cocina y a usar los tres tipos de campo de este apartado. La categoría ya la tienes desde el apartado *Campos Básicos y Relacionales*.

### Objetivos y Contexto

- **Chefs**: cada chef tiene una **especialidad** (una categoría de platos)
- **Computado Many2one**: al elegir la categoría de un plato, se propone un chef especialista en ella
- **Computado Many2many**: cada categoría muestra todos los ingredientes que usan sus platos
- **Related**: en el plato se ve la especialidad del chef asignado

```text
CATEGORÍA (1)
   ├──< PLATOS (N)
   │       ├── CHEF            calculado: un chef especialista en la categoría
   │       └──< INGREDIENTES (M:N)
   └──  INGREDIENTES USADOS    calculado: los de todos sus platos
CHEF
   ├── ESPECIALIDAD → CATEGORÍA
   └──< PLATOS ASIGNADOS (N)
```

### Pasos a Realizar

1. **Crear el modelo Chef** en `models/chef.py`

    Campos:

    - `name`: Char, obligatorio («Nombre»)
    - `specialty_id`: Many2one a Categoría («Especialidad»)
    - `dish_ids`: One2many a Plato («Platos asignados»), inverso de `chef_id` (lo creas en el paso 3)

2. **Registrar el modelo**

    - Impórtalo en `models/__init__.py`
    - Dale permisos en `security/ir.access.csv`
    - Crea `views/chef_views.xml` con lista, formulario y acción
    - Añade el menú **Chefs** dentro de Carta
    - Añade la vista al manifest, antes de `views/menus.xml`

3. **Campo computado Many2one: el chef del plato**

    En `models/dish.py`, crea `chef_id`:

    - Many2one a Chef («Chef»)
    - Computado con `_compute_chef_id`, con `store=True` (lo necesita el One2many `dish_ids` del chef) y `readonly=False` (se puede cambiar a mano)
    - Depende de `category_id`

    La lógica:

    - Si el plato no tiene categoría, el chef queda vacío (`False`)
    - Si la tiene, busca un chef cuya especialidad sea esa categoría y asígnalo
    - Si no encuentra ninguno, escribe un `_logger.warning` (ya tienes el logger del apartado anterior)

    Pistas:

    - `self.env['kitchen_tunombre.chef'].search([dominio], limit=1)`
    - El dominio es `[('specialty_id', '=', dish.category_id.id)]`
    - Recuerda dar valor al campo en **todos** los casos

4. **Campo computado Many2many: ingredientes de la categoría**

    En `models/category.py`, crea `ingredient_ids`:

    - Many2many a Ingrediente («Ingredientes usados»)
    - Computado con `_compute_ingredient_ids`, sin `store`
    - Reúne los ingredientes de todos los platos de la categoría, sin repetir

    Pistas:

    - Empieza con un recordset vacío: `self.env['kitchen_tunombre.ingredient']`
    - Une con `|`: `ingredients = ingredients | dish.ingredient_ids`
    - Depende de `'dish_ids.ingredient_ids'`

5. **Campo related: especialidad del chef**

    En `models/dish.py`, crea `chef_specialty_id`: un Many2one a Categoría («Especialidad del chef») con `related='chef_id.specialty_id'`.

    Sirve para detectar si alguien ha asignado a mano un chef de otra especialidad.

6. **Actualizar las vistas**

    - Plato (lista y formulario): `chef_id`; en el formulario, también `chef_specialty_id`
    - Categoría (formulario): `ingredient_ids` con `widget="many2many_tags"`

7. **Actualizar el módulo** (modelo y campos nuevos): Aplicaciones → ⋮ → Actualizar

### Datos de Prueba

| Tipo | Datos |
|---|---|
| **Categorías** (ya las tienes) | Entrantes, Principales, Postres, Sin clasificar |
| **Chefs** | Juan (Entrantes), María (Principales), Pedro (Postres) |
| **Platos** | Ensalada César (Entrantes: lechuga, queso), Ensalada mixta (Entrantes: lechuga, tomate), Tiramisú (Postres: queso, café) |

### Verificaciones y Resultado Esperado

| Prueba | Resultado esperado |
|---|---|
| Crear la Ensalada César con categoría Entrantes | Sin guardar, el chef pasa a ser **Juan** y la especialidad del chef, **Entrantes** |
| Cambiar la categoría de la Ensalada César a Principales | El chef cambia a **María** |
| Elegir a mano a Pedro como chef de la Ensalada César y guardar | Se mantiene Pedro; la especialidad del chef muestra **Postres** |
| Crear un plato con la categoría Sin clasificar | El chef queda vacío y aparece el aviso en el log |
| Abrir la categoría Entrantes | Ingredientes usados: **lechuga, queso y tomate** (la lechuga, una sola vez) |
| Quitar el tomate de la Ensalada mixta y volver a Entrantes | El tomate ya no aparece |
| Abrir a Pedro | En sus platos asignados aparecen los platos que tiene |

!!!question "Preguntas para Reflexionar"

    1. ¿Por qué `chef_id` necesita `store=True` y `ingredient_ids` no?
    2. ¿Qué pasaría si quitaras `readonly=False` de `chef_id`?
    3. Si cambias la especialidad de un chef, ¿se reasignan solos los platos? ¿Por qué? (Pista: mira el `@api.depends`)
    4. ¿Podrías mostrar en el **menú** los ingredientes de todos sus platos con un campo related? ¿Qué usarías?

## Enlaces de interés

- [Documentación oficial: Campos computados en la referencia del ORM (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#reference-fields-compute)
- [Documentación oficial: Campos related en la referencia del ORM (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#reference-fields-related)
- [Documentación oficial: Operaciones con recordsets (unión, intersección...) (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#reference-orm-records-operations)
- [Documentación oficial: Server framework 101 - Computed fields and onchanges (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/08_compute_onchange.html)
