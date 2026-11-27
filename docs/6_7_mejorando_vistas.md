---
title: Mejorando las vistas
description: Vistas de lista, formulario, búsqueda y kanban, widgets y datos de demostración en Odoo 20
---

# Mejorando las Vistas

Nuestro módulo ya tiene una lógica bastante completa, pero sus vistas son muy básicas: listas con unas pocas columnas y formularios con todos los campos en un solo bloque. En este apartado vamos a hacer que la aplicación sea **más cómoda y más informativa**:

- **Vista de lista**: colores según el estado, columnas opcionales, totales y widgets
- **Vista de formulario**: título, columnas y pestañas
- **Vista de búsqueda**: filtros y agrupaciones propios
- **Vista kanban**: tarjetas que se pueden arrastrar entre columnas
- Y, para terminar, **datos de demostración** para tener el módulo con datos nada más instalarlo

!!! note "Consulta rápida"
    Tienes un resumen de vistas, atributos y widgets en la chuleta [R2. Vistas y widgets](r2_vistas_widgets.md).

## Vista de Lista

### Decoraciones: Colores Según el Estado

Las **decoraciones** colorean las filas de una lista cuando se cumple una condición. Se escriben como atributos de la etiqueta `<list>`:

| Decoración | Estilo | Uso típico |
|---|---|---|
| `decoration-danger` | Rojo | Errores, urgencias |
| `decoration-warning` | Naranja | Advertencias, requiere atención |
| `decoration-success` | Verde | Correcto, completado |
| `decoration-info` | Azul | En curso, información |
| `decoration-muted` | Gris | Inactivo, terminado |
| `decoration-primary` | Color principal | Destacado |
| `decoration-bf` | Negrita | Importante |
| `decoration-it` | Cursiva | Secundario |

La condición es una **expresión Python** que usa los campos del registro, igual que `invisible` en el apartado de herencia.

#### Ejemplo: Estado del Sprint

Queremos ver de un vistazo qué sprints están **en curso** (azul) y cuáles **han terminado** (gris). Para eso necesitamos un campo que diga el estado del sprint. Es un campo computado, como los del apartado *Campos Computados*. En `models/sprint.py`, antes de `task_ids`:

```python
    status = fields.Selection(
        selection=[
            ('planned', 'Planificado'),
            ('current', 'En curso'),
            ('finished', 'Finalizado'),
        ],
        string="Estado",
        compute="_compute_status",
        help="Se calcula comparando las fechas del sprint con la fecha actual")
```

Y el método de cálculo:

```python
    @api.depends('start_date', 'end_date')
    def _compute_status(self):
        now = fields.Datetime.now()
        for sprint in self:
            if not sprint.start_date or sprint.start_date > now:
                sprint.status = 'planned'
            elif sprint.end_date and sprint.end_date < now:
                sprint.status = 'finished'
            else:
                sprint.status = 'current'
```

!!! tip "¿Por qué sin `store=True`?"
    El estado depende de la **fecha actual**, que cambia cada día. Si lo guardáramos, un sprint «En curso» seguiría así en la base de datos aunque ya hubiera terminado, porque nada lo recalcularía. Sin `store`, se calcula cada vez que se muestra y siempre está al día.

Ahora, la lista de sprints en `views/sprint_views.xml`:

```xml
      <list decoration-info="status == 'current'"
            decoration-muted="status == 'finished'">
        <field name="name"/>
        <field name="project_id"/>
        <field name="start_date"/>
        <field name="end_date"/>
        <field name="duration" avg="Duración media"/>
        <field name="status" widget="badge"
               decoration-info="status == 'current'"
               decoration-success="status == 'planned'"/>
      </list>
```

Fíjate en tres cosas nuevas:

- **Decoraciones en `<list>`**: colorean la **fila entera**
- **`widget="badge"` con decoraciones en el campo**: el estado se muestra como una etiqueta de color. Aquí las decoraciones solo afectan a ese campo
- **`avg="Duración media"`**: muestra al pie de la columna la **media** de los registros. El texto aparece al pasar el ratón por encima del valor. Con `sum="..."` se muestra la **suma**

Añade también `status` al formulario del sprint y actualiza el módulo (campo nuevo).

<figure markdown="span" align="center">
  ![Lista de sprints con decoraciones](./imgs/ejemploT/29_ListaSprintsDecoraciones.png){ width="75%" }
  <figcaption>Sprints en curso en azul, terminados en gris, y el estado como badge</figcaption>
</figure>

!!! warning "Los símbolos `<` y `>` dentro del XML"
    Las condiciones van dentro de un atributo XML, donde `<` y `>` tienen un significado especial. Hay que escribirlos así:

    | Python | En el XML |
    |---|---|
    | `<` | `&lt;` |
    | `<=` | `&lt;=` |
    | `>` | `&gt;` |
    | `>=` | `&gt;=` |

    Por ejemplo: `decoration-danger="duration &lt; 7"`. Los operadores `==`, `!=`, `and`, `or` y `not` se escriben tal cual.

!!! tip "Condiciones que no se solapen"
    Si una fila cumple varias condiciones, solo se verá **un** color. Para no tener sorpresas, escribe condiciones que no se solapen, como en el ejemplo: un sprint no puede estar a la vez en curso y terminado.

### Columnas Opcionales y Widgets: la Lista de Tareas

Ahora mejoramos la lista de tareas en `views/task_views.xml`:

```xml
      <list decoration-muted="is_done"
            decoration-danger="priority == 'high' and not is_done">
        <field name="code" optional="show"/>
        <field name="name"/>
        <field name="project_id"/>
        <field name="sprint_id" optional="show"/>
        <field name="developer_id" optional="show"/>
        <field name="technology_ids" widget="many2many_tags" optional="hide"/>
        <field name="priority" widget="priority"/>
        <field name="is_done" widget="boolean_toggle"/>
      </list>
```

- **Decoraciones**: las tareas terminadas en gris; las de prioridad alta sin terminar, en rojo
- **`optional="show"` / `optional="hide"`**: el usuario puede mostrar u ocultar esas columnas desde el icono de ajustes del final de la cabecera. Con `show` aparecen al principio; con `hide`, ocultas. Las columnas sin `optional` se ven siempre
- **`widget="priority"`**: muestra la prioridad como **estrellas** que se pueden pulsar desde la propia lista
- **`widget="boolean_toggle"`**: un interruptor en lugar de la casilla, también se puede pulsar desde la lista

<figure markdown="span" align="center">
  ![Lista de tareas](./imgs/ejemploT/30_ListaTareasWidgets.png){ width="75%" }
  <figcaption>Lista de tareas con decoraciones, prioridad en estrellas e interruptor</figcaption>
</figure>

### Listas Editables

En modelos sencillos es más cómodo editar **directamente en la lista**, sin abrir el formulario. En `views/technology_views.xml`:

```xml
      <list editable="bottom">
        <field name="name"/>
        <field name="description"/>
      </list>
```

Con `editable="bottom"` las filas nuevas se añaden al final; con `editable="top"`, al principio. Al pulsar en una fila, se edita en el sitio.

!!! tip "Solo para modelos sencillos"
    Una lista editable solo muestra las columnas de la lista: si el modelo tiene muchos campos o lógica que se ve en el formulario, es mejor mantener el formulario. Las tecnologías (nombre y descripción) son un buen candidato. Las tareas, no.

### Widgets Más Usados

Un **widget** cambia **cómo se muestra y se edita** un campo. Algunos de los más útiles en Odoo 20:

| Widget | Tipo de campo | Qué hace |
|---|---|---|
| `badge` | Selection, Char, Many2one | Etiqueta de color (admite decoraciones) |
| `many2many_tags` | Many2many | Etiquetas en lugar de una lista |
| `priority` | Selection | Estrellas |
| `boolean_toggle` | Boolean | Interruptor |
| `boolean_favorite` | Boolean | Estrella de favorito |
| `progressbar` | Integer, Float | Barra de progreso (0 a 100) |
| `handle` | Integer | Asa para ordenar filas arrastrando |
| `image` | Image, Binary | Muestra la imagen |
| `url`, `email`, `phone` | Char | Enlace a la web, al correo o al teléfono |
| `relative_date` | Date, Datetime | «Dentro de 5 días», «hace 2 días» |

!!! warning "Widgets de versiones anteriores"
    En apuntes antiguos verás `remaining_days`: en Odoo 20 se llama `relative_date`. Si usas un widget que no existe, Odoo **no da error**: muestra el campo de la forma normal y solo deja un aviso en la consola del navegador (F12): `Missing widget: remaining_days`. Si un widget «no hace nada», revisa su nombre.

!!! tip "Ver todos los widgets de tu Odoo"
    ```bash
    docker exec odoo_sergio ls /usr/lib/python3/dist-packages/odoo/addons/web/static/src/views/fields
    ```

**Decoraciones o widgets**: las **decoraciones** cambian el **color** según una condición; los **widgets** cambian **cómo se muestra y cómo se usa** el campo.

## Vista de Formulario

Hasta ahora, nuestros formularios tienen todos los campos en un solo `<group>`. Odoo ofrece varios elementos para organizarlos mejor. Así queda el formulario de la tarea:

```xml
      <form>
        <sheet>
          <div class="oe_title">
            <field name="code"/>
            <h1>
              <field name="name" placeholder="Nombre de la tarea"/>
            </h1>
          </div>
          <group>
            <group string="Planificación">
              <field name="project_id"/>
              <field name="sprint_id"/>
              <field name="sprint_end_date"/>
              <field name="start_date"/>
              <field name="end_date"/>
            </group>
            <group string="Equipo">
              <field name="priority" widget="priority"/>
              <field name="user_id"/>
              <field name="developer_id"
                     domain="[('is_developer', '=', True)]"
                     context="{'form_view_ref': 'tasks_sergio.partner_view_form_developer',
                               'default_is_developer': True}"/>
              <field name="is_done" widget="boolean_toggle"/>
            </group>
          </group>
          <notebook>
            <page string="Descripción" name="description">
              <field name="description" placeholder="Describe la tarea..."/>
            </page>
            <page string="Tecnologías" name="technologies">
              <field name="technology_ids" widget="many2many_tags"/>
            </page>
          </notebook>
        </sheet>
      </form>
```

| Elemento | Para qué |
|---|---|
| `<div class="oe_title">` + `<h1>` | El nombre como **título grande**, igual que en los contactos |
| `placeholder` | Texto de ayuda en gris cuando el campo está vacío |
| `<group>` con dos `<group>` dentro | **Dos columnas**. Con `string`, cada columna lleva un título |
| `<notebook>` + `<page>` | **Pestañas**. Dale a cada `page` un `name`: así se podrá localizar si otro módulo hereda la vista (apartado de herencia) |

!!! tip "Campos fuera de un `<group>`"
    Dentro de un `<group>` cada campo lleva su etiqueta a la izquierda. Fuera (como `description` en su pestaña), el campo ocupa todo el ancho y no muestra etiqueta: perfecto para textos largos y listas.

<figure markdown="span" align="center">
  ![Formulario de tarea](./imgs/ejemploT/31_FormularioTarea.png){ width="75%" }
  <figcaption>Formulario de tarea con título, dos columnas y pestañas</figcaption>
</figure>

## Vista de Búsqueda

Al escribir en el buscador, Odoo busca por defecto solo en el nombre. Con una **vista de búsqueda** decidimos en qué campos busca y qué filtros y agrupaciones ofrece. En `views/task_views.xml`, después del formulario:

```xml
  <record model="ir.ui.view" id="task_view_search">
    <field name="name">tasks_sergio.task.search</field>
    <field name="model">tasks_sergio.task</field>
    <field name="arch" type="xml">
      <search>
        <!-- Campos en los que busca lo que escribimos -->
        <field name="name"/>
        <field name="project_id"/>
        <field name="developer_id"/>
        <field name="technology_ids"/>
        <!-- Filtros -->
        <filter name="my_tasks" string="Mis tareas" domain="[('user_id', '=', uid)]"/>
        <separator/>
        <filter name="pending" string="Pendientes" domain="[('is_done', '=', False)]"/>
        <filter name="done" string="Finalizadas" domain="[('is_done', '=', True)]"/>
        <separator/>
        <filter name="high_priority" string="Prioridad alta" domain="[('priority', '=', 'high')]"/>
        <!-- Agrupaciones -->
        <filter name="group_project" string="Proyecto" context="{'group_by': 'project_id'}"/>
        <filter name="group_sprint" string="Sprint" context="{'group_by': 'sprint_id'}"/>
        <filter name="group_developer" string="Desarrollador" context="{'group_by': 'developer_id'}"/>
      </search>
    </field>
  </record>
```

| Elemento | Para qué |
|---|---|
| `<field>` | Al escribir en el buscador, Odoo ofrece buscar en ese campo («Buscar Proyecto: web») |
| `<filter domain="...">` | Un **filtro** en el menú del buscador. El `domain` es la misma condición que en `search()` |
| `uid` | El id del usuario conectado: «Mis tareas» son las que tengo como responsable |
| `<separator/>` | Separa grupos de filtros (ver abajo) |
| `<filter context="{'group_by': ...}">` | Una **agrupación**: aparece en la columna «Agrupar por» |

!!! note "Cómo se combinan los filtros"
    - Filtros del **mismo grupo** (sin `<separator/>` entre ellos) se combinan con **O**: «Pendientes» + «Finalizadas» muestra las dos cosas
    - Filtros de **grupos distintos** se combinan con **Y**: «Mis tareas» + «Pendientes» muestra mis tareas que están pendientes

### Un Filtro Activado por Defecto

Normalmente no nos interesan las tareas ya terminadas. Podemos hacer que la acción abra la lista con el filtro **Pendientes** ya activado, con el prefijo `search_default_` y el `name` del filtro:

```xml
  <record model="ir.actions.act_window" id="task_action">
    <field name="name">Tareas</field>
    <field name="res_model">tasks_sergio.task</field>
    <field name="view_mode">list,kanban,form</field>
    <field name="context">{'search_default_pending': 1}</field>
  </record>
```

Es la misma idea que `default_` del apartado de herencia, pero para los filtros. El usuario puede quitarlo con la ✕.

<figure markdown="span" align="center">
  ![Búsqueda de tareas](./imgs/ejemploT/32_BusquedaTareas.png){ width="75%" }
  <figcaption>Filtros y agrupaciones propios; «Pendientes» activado por defecto</figcaption>
</figure>

## Vista Kanban

La vista **kanban** muestra los registros como **tarjetas** agrupadas en columnas, como un tablero de tareas. En `views/task_views.xml`:

```xml
  <record model="ir.ui.view" id="task_view_kanban">
    <field name="name">tasks_sergio.task.kanban</field>
    <field name="model">tasks_sergio.task</field>
    <field name="arch" type="xml">
      <kanban default_group_by="sprint_id">
        <templates>
          <t t-name="card">
            <field name="name" class="fw-bold fs-5"/>
            <field name="project_id"/>
            <field name="technology_ids" widget="many2many_tags"/>
            <footer>
              <field name="priority" widget="priority"/>
              <field name="developer_id" class="ms-auto"/>
            </footer>
          </t>
        </templates>
      </kanban>
    </field>
  </record>
```

Y añadimos `kanban` al `view_mode` de la acción (ya lo has visto arriba): `list,kanban,form`. Aparecerá un botón para cambiar entre lista y kanban.

| Elemento | Para qué |
|---|---|
| `default_group_by="sprint_id"` | Una **columna por sprint**. Arrastrando una tarjeta a otra columna, **cambias el sprint** de la tarea |
| `<t t-name="card">` | La plantilla de la **tarjeta**: los campos que se muestran en cada una |
| `class="fw-bold fs-5"` | Clases de Bootstrap: negrita y letra más grande |
| `<footer>` | Pie de la tarjeta. `ms-auto` empuja el desarrollador a la derecha |

!!! danger "En Odoo 20 la plantilla se llama `card`"
    En apuntes y ejemplos de versiones anteriores verás `<t t-name="kanban-box">` con `<div>`, `oe_kanban_global_click`, etc. **En Odoo 20 ya no funciona**: el módulo se instala, pero al abrir la vista kanban aparece un error que dice que falta la plantilla `card`. Usa siempre `<t t-name="card">`.

<figure markdown="span" align="center">
  ![Kanban de tareas](./imgs/ejemploT/33_KanbanTareas.png){ width="75%" }
  <figcaption>Tareas agrupadas por sprint en la vista kanban</figcaption>
</figure>

Actualiza el módulo (vistas nuevas) y prueba a arrastrar una tarea de un sprint a otro.

## Datos de Demostración

Cada vez que creamos una base de datos nueva para probar, el módulo aparece **vacío** y hay que crear proyectos, sprints y tareas a mano. Los **datos de demostración** resuelven esto: son registros que el módulo crea solo al instalarse, **si la base de datos se creó con datos de demostración**.

### El Fichero `demo/demo.xml`

El `odoo scaffold` ya nos creó `demo/demo.xml` con un ejemplo comentado. Lo sustituimos por nuestros datos:

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
  <!-- Tecnologías -->
  <record id="demo_technology_python" model="tasks_sergio.technology">
    <field name="name">Python</field>
  </record>
  <record id="demo_technology_postgresql" model="tasks_sergio.technology">
    <field name="name">PostgreSQL</field>
  </record>

  <!-- Proyecto -->
  <record id="demo_project_web" model="tasks_sergio.project">
    <field name="name">Tienda web</field>
    <field name="description">Tienda online para una librería</field>
  </record>

  <!-- Sprint en curso: empieza hace 2 días -->
  <record id="demo_sprint_web_1" model="tasks_sergio.sprint">
    <field name="name">Web Sprint 1</field>
    <field name="project_id" ref="demo_project_web"/>
    <field name="start_date" eval="(DateTime.today() - relativedelta(days=2)).strftime('%Y-%m-%d 08:00:00')"/>
    <field name="duration">14</field>
  </record>
  ...
</odoo>
```

Es la misma estructura que el fichero de la etiqueta «Desarrollador» del apartado de herencia. Lo nuevo es cómo se rellenan los campos:

| Forma | Para qué | Ejemplo |
|---|---|---|
| Texto dentro de `<field>` | Valores sencillos: textos, números, claves de Selection | `<field name="duration">14</field>` |
| `ref="..."` | Un **Many2one**: el `id` de otro registro del fichero | `<field name="project_id" ref="demo_project_web"/>` |
| `eval="..."` | Una **expresión Python**: booleanos, fechas calculadas, Many2many | `eval="True"` |

Para un **Many2many** se usa `Command.set` con la lista de registros:

```xml
    <field name="technology_ids" eval="[Command.set([ref('demo_technology_python'), ref('demo_technology_postgresql')])]"/>
```

!!! tip "Fechas relativas"
    Con `eval` y `relativedelta`, la fecha se calcula **al instalar**: el sprint de ejemplo empieza siempre dos días antes de la instalación, así que siempre está en curso.

En el manifest, los datos de demostración van en una lista **aparte**, `demo`:

```python
    'data': [
        ...
        'views/menus.xml',
    ],
    'demo': [
        'demo/demo.xml',
    ],
```

### Cuándo se Cargan

Los ficheros de `demo` solo se cargan en bases de datos con datos de demostración:

- **Base de datos nueva**: al crearla desde el gestor de bases de datos (`http://localhost:8069/web/database/manager`), marca la casilla **Demo Data** (el gestor aparece en inglés). Al instalar el módulo, se cargarán sus datos de ejemplo
- **Base de datos existente sin datos de demostración**: no se cargan. Se pueden forzar con:

```bash
docker exec odoo_sergio odoo module force-demo -d nombre_bd
```

!!! warning "`force-demo` carga los datos de demostración de **todos** los módulos"
    No solo los nuestros: también decenas de contactos y empresas de ejemplo de Odoo. Y **no se puede deshacer**. Úsalo solo en una base de datos de pruebas.

!!! note "Los datos de demostración no ejecutan los `onchange`"
    La desarrolladora de ejemplo se crea con `is_developer` marcado, pero **sin** la etiqueta «Desarrollador»: el `@api.onchange` del apartado de herencia solo se ejecuta en el formulario, no al cargar datos. Si la queremos, hay que ponerla en el XML (`category_id`).

<figure markdown="span" align="center">
  ![Crear base de datos con datos de demostración](./imgs/ejemploT/24_EjemploCreacionNuevaBBDD.png){ width="60%" }
  <figcaption>Base de datos nueva con la casilla Demo Data marcada</figcaption>
</figure>

??? note "Código completo de la sesión"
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

        status = fields.Selection(
            selection=[
                ('planned', 'Planificado'),
                ('current', 'En curso'),
                ('finished', 'Finalizado'),
            ],
            string="Estado",
            compute="_compute_status",
            help="Se calcula comparando las fechas del sprint con la fecha actual")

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

        @api.depends('start_date', 'end_date')
        def _compute_status(self):
            now = fields.Datetime.now()
            for sprint in self:
                if not sprint.start_date or sprint.start_date > now:
                    sprint.status = 'planned'
                elif sprint.end_date and sprint.end_date < now:
                    sprint.status = 'finished'
                else:
                    sprint.status = 'current'

        @api.constrains('duration')
        def _check_duration(self):
            for sprint in self:
                if sprint.duration < 1 or sprint.duration > 30:
                    raise ValidationError(
                        "La duración del sprint debe estar entre 1 y 30 días.")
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
          <list decoration-muted="is_done"
                decoration-danger="priority == 'high' and not is_done">
            <field name="code" optional="show"/>
            <field name="name"/>
            <field name="project_id"/>
            <field name="sprint_id" optional="show"/>
            <field name="developer_id" optional="show"/>
            <field name="technology_ids" widget="many2many_tags" optional="hide"/>
            <field name="priority" widget="priority"/>
            <field name="is_done" widget="boolean_toggle"/>
          </list>
        </field>
      </record>

      <record model="ir.ui.view" id="task_view_form">
        <field name="name">tasks_sergio.task.form</field>
        <field name="model">tasks_sergio.task</field>
        <field name="arch" type="xml">
          <form>
            <sheet>
              <div class="oe_title">
                <field name="code"/>
                <h1>
                  <field name="name" placeholder="Nombre de la tarea"/>
                </h1>
              </div>
              <group>
                <group string="Planificación">
                  <field name="project_id"/>
                  <field name="sprint_id"/>
                  <field name="sprint_end_date"/>
                  <field name="start_date"/>
                  <field name="end_date"/>
                </group>
                <group string="Equipo">
                  <field name="priority" widget="priority"/>
                  <field name="user_id"/>
                  <field name="developer_id"
                         domain="[('is_developer', '=', True)]"
                         context="{'form_view_ref': 'tasks_sergio.partner_view_form_developer',
                                   'default_is_developer': True}"/>
                  <field name="is_done" widget="boolean_toggle"/>
                </group>
              </group>
              <notebook>
                <page string="Descripción" name="description">
                  <field name="description" placeholder="Describe la tarea..."/>
                </page>
                <page string="Tecnologías" name="technologies">
                  <field name="technology_ids" widget="many2many_tags"/>
                </page>
              </notebook>
            </sheet>
          </form>
        </field>
      </record>

      <record model="ir.ui.view" id="task_view_search">
        <field name="name">tasks_sergio.task.search</field>
        <field name="model">tasks_sergio.task</field>
        <field name="arch" type="xml">
          <search>
            <!-- Campos en los que busca lo que escribimos -->
            <field name="name"/>
            <field name="project_id"/>
            <field name="developer_id"/>
            <field name="technology_ids"/>
            <!-- Filtros -->
            <filter name="my_tasks" string="Mis tareas" domain="[('user_id', '=', uid)]"/>
            <separator/>
            <filter name="pending" string="Pendientes" domain="[('is_done', '=', False)]"/>
            <filter name="done" string="Finalizadas" domain="[('is_done', '=', True)]"/>
            <separator/>
            <filter name="high_priority" string="Prioridad alta" domain="[('priority', '=', 'high')]"/>
            <!-- Agrupaciones -->
            <filter name="group_project" string="Proyecto" context="{'group_by': 'project_id'}"/>
            <filter name="group_sprint" string="Sprint" context="{'group_by': 'sprint_id'}"/>
            <filter name="group_developer" string="Desarrollador" context="{'group_by': 'developer_id'}"/>
          </search>
        </field>
      </record>

      <record model="ir.ui.view" id="task_view_kanban">
        <field name="name">tasks_sergio.task.kanban</field>
        <field name="model">tasks_sergio.task</field>
        <field name="arch" type="xml">
          <kanban default_group_by="sprint_id">
            <templates>
              <t t-name="card">
                <field name="name" class="fw-bold fs-5"/>
                <field name="project_id"/>
                <field name="technology_ids" widget="many2many_tags"/>
                <footer>
                  <field name="priority" widget="priority"/>
                  <field name="developer_id" class="ms-auto"/>
                </footer>
              </t>
            </templates>
          </kanban>
        </field>
      </record>

      <record model="ir.actions.act_window" id="task_action">
        <field name="name">Tareas</field>
        <field name="res_model">tasks_sergio.task</field>
        <field name="view_mode">list,kanban,form</field>
        <field name="context">{'search_default_pending': 1}</field>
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
          <list decoration-info="status == 'current'"
                decoration-muted="status == 'finished'">
            <field name="name"/>
            <field name="project_id"/>
            <field name="start_date"/>
            <field name="end_date"/>
            <field name="duration" avg="Duración media"/>
            <field name="status" widget="badge"
                   decoration-info="status == 'current'"
                   decoration-success="status == 'planned'"/>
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
                <field name="status"/>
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
          <list editable="bottom">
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
                <field name="developer_ids" widget="many2many_tags"/>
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

    **`demo/demo.xml`**
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <odoo>
      <!-- Tecnologías -->
      <record id="demo_technology_python" model="tasks_sergio.technology">
        <field name="name">Python</field>
      </record>
      <record id="demo_technology_postgresql" model="tasks_sergio.technology">
        <field name="name">PostgreSQL</field>
      </record>

      <!-- Proyecto -->
      <record id="demo_project_web" model="tasks_sergio.project">
        <field name="name">Tienda web</field>
        <field name="description">Tienda online para una librería</field>
      </record>

      <!-- Sprint en curso: empieza hace 2 días -->
      <record id="demo_sprint_web_1" model="tasks_sergio.sprint">
        <field name="name">Web Sprint 1</field>
        <field name="project_id" ref="demo_project_web"/>
        <field name="start_date" eval="(DateTime.today() - relativedelta(days=2)).strftime('%Y-%m-%d 08:00:00')"/>
        <field name="duration">14</field>
      </record>

      <!-- Desarrolladora (contacto) -->
      <record id="demo_developer_ana" model="res.partner">
        <field name="name">Ana Torres</field>
        <field name="is_developer" eval="True"/>
        <field name="technology_ids" eval="[Command.set([ref('demo_technology_python'), ref('demo_technology_postgresql')])]"/>
      </record>

      <!-- Tareas -->
      <record id="demo_task_database" model="tasks_sergio.task">
        <field name="name">Diseñar la base de datos</field>
        <field name="project_id" ref="demo_project_web"/>
        <field name="developer_id" ref="demo_developer_ana"/>
        <field name="priority">high</field>
        <field name="technology_ids" eval="[Command.set([ref('demo_technology_postgresql')])]"/>
      </record>
      <record id="demo_task_catalog" model="tasks_sergio.task">
        <field name="name">Catálogo de libros</field>
        <field name="project_id" ref="demo_project_web"/>
        <field name="developer_id" ref="demo_developer_ana"/>
        <field name="technology_ids" eval="[Command.set([ref('demo_technology_python')])]"/>
      </record>
    </odoo>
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
            'data/res_partner_category_data.xml',
            'views/project_views.xml',
            'views/task_views.xml',
            'views/sprint_views.xml',
            'views/technology_views.xml',
            'views/res_partner_views.xml',
            'views/menus.xml',
        ],
        'demo': [
            'demo/demo.xml',
        ],
    }
    ```

---

## 🧩 Tu Turno: Gestor de Cocina

Vas a mejorar las vistas de tu proyecto de cocina y a añadirle datos de demostración.

### Pasos a Realizar

1. **Lista de platos**

    Columnas: código (opcional, visible), nombre, categoría, chef (opcional, visible), precio, descuento (opcional, oculta), precio final y disponible (con `boolean_toggle`).

    Decoraciones:

    - **Gris**: platos no disponibles
    - **Verde**: platos con descuento
    - **Naranja**: platos con precio final de más de 20 €

    Añade al pie del precio final el **precio medio**.

    Pista: no necesitas campos nuevos. `decoration-warning="final_price &gt; 20"`

2. **Formulario de plato**

    - El nombre como título (`oe_title` + `<h1>`) con el código encima
    - Dos columnas: **Carta** (categoría, chef, especialidad del chef, tiempo de preparación, disponible) y **Precio** (precio, precio con IVA, descuento, precio final)
    - Pestañas: **Ingredientes**, **Menús** y **Descripción**

3. **Búsqueda de platos**

    - Buscar por nombre, categoría e ingrediente
    - Filtros: **Disponibles**; y en otro grupo, **Con descuento** y **Con alérgenos**
    - Agrupar por **Categoría** y por **Chef**
    - Que la acción abra con **Disponibles** activado

    Pista: el filtro de alérgenos busca a través de la relación: `[('ingredient_ids.is_allergen', '=', True)]`

4. **Kanban de platos**

    Tarjetas agrupadas por categoría con el nombre, los ingredientes y, en el pie, el chef y el precio final. Añade `kanban` al `view_mode` de la acción.

5. **Lista de menús**

    Añade la fecha de fin y el precio total (con su **suma** al pie). Decoraciones:

    - **Azul**: menús activos
    - **Gris**: menús que ya han terminado

    Pista: en las decoraciones puedes usar `current_date` (la fecha de hoy): `decoration-muted="end_date and end_date &lt; current_date"`

6. **Lista de ingredientes**

    Hazla **editable** (`editable="bottom"`) con nombre, alérgeno y descripción, y los alérgenos en **rojo**.

7. **Datos de demostración**

    Sustituye `demo/demo.xml` por: dos categorías, dos ingredientes (uno alérgeno), un chef, dos platos y un menú activo con esos platos. Comprueba que `demo/demo.xml` está en la lista `demo` del manifest.

8. **Actualizar y comprobar**

    Actualiza el módulo. Para probar los datos de demostración, crea una base de datos **nueva con datos de demostración** e instala tu módulo en ella.

### Datos de Prueba

En tu base de datos de trabajo, asegúrate de tener al menos:

| Plato | Precio | Descuento | Disponible |
|---|---|---|---|
| Ensalada César | 8,50 € | 0 % | Sí |
| Solomillo | 28 € | 0 % | Sí |
| Pizza Margarita | 12 € | 10 % | Sí |
| Paella | 18 € | 0 % | **No** |

Y un menú con fecha de fin ya pasada (por ejemplo, «Menú Navidad» del año pasado).

### Verificaciones y Resultado Esperado

| Prueba | Resultado esperado |
|---|---|
| Lista de platos | Paella no disponible en gris, Pizza Margarita en verde, Solomillo de 28 € en naranja |
| Pie de la lista de platos | El precio medio de los platos visibles |
| Icono de ajustes de la lista | Puedes mostrar la columna Descuento |
| Abrir Platos | Filtro **Disponibles** activado; al quitarlo aparece la Paella |
| Filtro Con alérgenos | Solo los platos con algún ingrediente alérgeno |
| Vista kanban | Columnas por categoría; arrastrar un plato a otra categoría le cambia la categoría (y el chef propuesto) |
| Lista de menús | El menú activo en azul, uno con fecha de fin pasada en gris, y el total al pie |
| Lista de ingredientes | Se editan en la propia lista; los alérgenos en rojo |
| Base de datos nueva con datos de demostración | Al instalar el módulo aparecen tus datos de ejemplo |

!!!question "Preguntas para Reflexionar"

    1. ¿Por qué en la lista de platos no hace falta un campo `is_expensive` para la decoración naranja?
    2. Si marcas a la vez los filtros «Con descuento» y «Con alérgenos», ¿qué platos aparecen? ¿Y si los separas con `<separator/>`?
    3. Al arrastrar un plato en el kanban a otra categoría, ¿por qué cambia también el chef?
    4. ¿Por qué los datos de demostración no van en la lista `data` del manifest?

## Enlaces de interés

- [Documentación oficial: Vistas (list, form, search, kanban) (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html)
- [Documentación oficial: Ficheros de datos y `eval` (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/data.html)
- [Documentación oficial: Server framework 101 - Add the sprinkles (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/11_sprinkles.html)
- [Bootstrap 5: clases de utilidades (márgenes, texto, flex)](https://getbootstrap.com/docs/5.3/utilities/api/)
