---
title: Botones y Estados
description: Flujos de estado con statusbar, botones que llaman a métodos Python, UserError y botones inteligentes en Odoo 20
---

# Botones y Estados

Hasta ahora nuestro módulo **guarda datos**, pero no **hace cosas**. En un ERP real los documentos pasan por fases: un presupuesto se confirma, un pedido se entrega, una factura se cobra. Cada paso lo da el usuario pulsando un botón, y el programa comprueba si ese paso está permitido.

En este apartado vamos a:

- Sustituir el booleano «Finalizada» por un **campo de estado** con varias fases
- Mostrar ese estado como una **barra de estado** (*statusbar*) en el formulario
- Añadir **botones** que llaman a **métodos Python** para cambiar de fase
- Mostrar cada botón **solo cuando tiene sentido** (`invisible`)
- Avisar al usuario con **`UserError`** cuando un paso no está permitido
- Crear un **botón inteligente** (*smart button*) que muestra cuántas tareas tiene un proyecto y las abre

El flujo de nuestras tareas será este:

**Borrador** → **En curso** → **En revisión** → **Hecha**, con la posibilidad de cancelar.

| Botón | Desde | Pasa a |
|---|---|---|
| Empezar | Borrador | En curso |
| Enviar a revisión | En curso | En revisión |
| Aprobar | En revisión | Hecha |
| Rechazar | En revisión | En curso |
| Cancelar | Borrador, En curso o En revisión | Cancelada |
| Pasar a borrador | Cancelada | Borrador |

## El Campo de Estado

### Por qué un Booleano se Queda Corto

En el apartado *Mejorando las Vistas* usamos el campo `is_done` (Finalizada) para colorear las tareas y filtrar las pendientes. Pero una tarea no está solo «hecha» o «sin hacer»: puede estar sin empezar, en marcha, esperando revisión o cancelada. Para eso se usa un campo `Selection` que en Odoo se llama, por convención, **`state`**.

En `models/task.py`, **sustituye** el campo `is_done` por:

```python
    state = fields.Selection(
        selection=[
            ('draft', 'Borrador'),
            ('in_progress', 'En curso'),
            ('review', 'En revisión'),
            ('done', 'Hecha'),
            ('cancelled', 'Cancelada'),
        ],
        string="Estado",
        default='draft',
        required=True,
        help="Fase en la que se encuentra la tarea")
```

- `default='draft'`: toda tarea nueva empieza en borrador
- `required=True`: una tarea **siempre** tiene estado

!!! warning "Al quitar un campo, Odoo borra su columna"
    Al actualizar el módulo, Odoo **elimina la columna** `is_done` de la tabla, y con ella lo que hubiera guardado. Las tareas que ya existían reciben el valor por defecto, `draft`: las que tenías como finalizadas aparecerán en **Borrador**. Cámbialas a mano (lo haremos con los botones) o, si fueran muchas, sería un trabajo de migración de datos, que queda fuera del curso.

### Actualizar las Vistas que Usaban `is_done`

Si quitamos `is_done` y alguna vista lo sigue usando, el módulo **no se actualiza**: da el error `Field "is_done" does not exist in model "tasks_sergio.task"`. Antes de actualizar, busca `is_done` en la carpeta `views/` y en `demo/` y cámbialo por `state`:

**Lista de tareas** (`views/task_views.xml`): las decoraciones usan ahora el estado, y la columna «Finalizada» se sustituye por el estado como **etiqueta de color** (`badge`), igual que el estado del sprint:

```xml
      <list decoration-muted="state in ('done', 'cancelled')"
            decoration-danger="priority == 'high' and state not in ('done', 'cancelled')">
        ...
        <field name="priority" widget="priority"/>
        <field name="state" widget="badge"
               decoration-info="state == 'in_progress'"
               decoration-warning="state == 'review'"
               decoration-success="state == 'done'"/>
      </list>
```

**Formulario**: borra la línea de `is_done` del grupo «Equipo». El estado irá en la cabecera, como vemos enseguida.

**Búsqueda**: los filtros pasan a usar el estado, y añadimos una agrupación por estado:

```xml
        <filter name="pending" string="Pendientes" domain="[('state', 'not in', ['done', 'cancelled'])]"/>
        <filter name="done" string="Hechas" domain="[('state', '=', 'done')]"/>
        ...
        <filter name="group_state" string="Estado" context="{'group_by': 'state'}"/>
```

!!! tip "Mantén los nombres de los filtros"
    El filtro sigue llamándose `pending`, así que el `search_default_pending` de la acción sigue funcionando sin tocarlo.

**Kanban**: añade el estado al pie de la tarjeta, junto a la prioridad:

```xml
            <footer>
              <field name="priority" widget="priority"/>
              <field name="state" widget="badge"/>
              <field name="developer_id" class="ms-auto"/>
            </footer>
```

**Datos de demostración**: si quieres que alguna tarea de ejemplo no empiece en borrador, indícalo con `<field name="state">in_progress</field>`.

## La Cabecera del Formulario

### La Barra de Estado

Los formularios de Odoo tienen una zona especial **encima de la hoja**: la cabecera, `<header>`. Ahí van los botones de acción y la barra de estado. Se escribe **dentro de `<form>` y antes de `<sheet>`**:

```xml
      <form>
        <header>
          <field name="state" widget="statusbar"
                 statusbar_visible="draft,in_progress,review,done"/>
        </header>
        <sheet>
          ...
```

- `widget="statusbar"`: muestra el `Selection` como una flecha de fases, con la actual resaltada
- `statusbar_visible`: qué estados se ven **siempre**. «Cancelada» no está en la lista: solo aparece cuando la tarea está cancelada. Así la barra muestra el camino normal y no se llena de estados excepcionales

!!! danger "No hagas la barra clicable"
    La barra admite `options="{'clickable': '1'}"` para cambiar de estado pulsando en ella. Es cómodo, pero **se salta todas las comprobaciones** que vamos a programar en los botones: el usuario podría pasar una tarea de Borrador a Hecha directamente. En un flujo con reglas, los cambios de estado se hacen con botones.

### Botones que Llaman a Métodos Python

Un botón con `type="object"` llama a un **método del modelo** cuyo nombre se indica en `name`. Por convención, estos métodos empiezan por **`action_`**.

Empezamos por el primero. En la cabecera, **antes** de la barra de estado:

```xml
        <header>
          <button name="action_start" string="Empezar" type="object"
                  class="oe_highlight" invisible="state != 'draft'"/>
          <field name="state" widget="statusbar"
                 statusbar_visible="draft,in_progress,review,done"/>
        </header>
```

- `name="action_start"`: el método que se ejecuta
- `string`: el texto del botón
- `class="oe_highlight"`: botón principal, en el color de Odoo. Los demás salen en gris
- `invisible="state != 'draft'"`: el botón **solo aparece** en las tareas en borrador. Es la misma sintaxis que usamos en el apartado de herencia

Y en `models/task.py`, al final de la clase:

```python
    def action_start(self):
        for task in self:
            task.state = 'in_progress'
            task.start_date = fields.Datetime.now()
```

Al pulsar «Empezar», Odoo **guarda el formulario** (si había cambios), llama a `action_start` con la tarea abierta en `self` y **recarga** el formulario: la barra avanza a «En curso» y el botón desaparece.

!!! note "¿Por qué el bucle `for task in self`?"
    Igual que en los computados, `self` es un **conjunto de registros**. Desde el formulario contiene una sola tarea, pero el mismo método se puede llamar para varias a la vez (desde código o desde la lista). Con el bucle funciona en los dos casos.

!!! tip "Actualizar el módulo"
    El campo `state` es nuevo, así que hay que **actualizar** el módulo (Aplicaciones → ⋮ → Actualizar). Después, los cambios en los métodos `action_*` se recargan solos con `--dev=all`.

### El Resto de Botones

Con el mismo patrón añadimos el resto del flujo. La cabecera completa queda así:

```xml
        <header>
          <button name="action_start" string="Empezar" type="object"
                  class="oe_highlight" invisible="state != 'draft'"/>
          <button name="action_send_review" string="Enviar a revisión" type="object"
                  class="oe_highlight" invisible="state != 'in_progress'"/>
          <button name="action_approve" string="Aprobar" type="object"
                  class="oe_highlight" invisible="state != 'review'"/>
          <button name="action_reject" string="Rechazar" type="object"
                  invisible="state != 'review'"/>
          <button name="action_cancel" string="Cancelar" type="object"
                  invisible="state in ('done', 'cancelled')"
                  confirm="¿Seguro que quieres cancelar la tarea?"/>
          <button name="action_draft" string="Pasar a borrador" type="object"
                  invisible="state != 'cancelled'"/>
          <field name="state" widget="statusbar"
                 statusbar_visible="draft,in_progress,review,done"/>
        </header>
```

- En cada estado solo se ve **un** botón principal (`oe_highlight`): el siguiente paso natural
- `confirm`: antes de ejecutar el método, Odoo pide confirmación con ese texto. Úsalo en acciones delicadas, como cancelar

<figure markdown="span" align="center">
  ![Cabecera de una tarea en revisión](./imgs/ejemploT/33_BotonesEstadoTarea.png){ width="80%" }
  <figcaption>Tarea en revisión: solo se ven los botones que tienen sentido en ese estado</figcaption>
</figure>

<figure markdown="span" align="center">
  ![Confirmación al cancelar](./imgs/ejemploT/34_ConfirmarCancelarTarea.png){ width="80%" }
  <figcaption>El atributo confirm pide confirmación antes de llamar al método</figcaption>
</figure>

## Comprobar las Reglas: `UserError`

### `invisible` no Protege Nada

Ocultar un botón es **comodidad para el usuario**, no seguridad. Un método público como `action_approve` se puede llamar desde código, desde otra vista o con una llamada a la API de Odoo aunque el botón no se vea. Por eso **cada método comprueba que el paso está permitido**, y si no lo está, lanza una excepción `UserError`.

Ya conocemos `ValidationError` del apartado *Validaciones y Valores por Defecto*. La diferencia:

| Excepción | Cuándo se usa |
|---|---|
| `ValidationError` | En `@api.constrains`: los **datos** guardados no son válidos (fechas al revés, precio negativo…) |
| `UserError` | En métodos de botón: la **operación** que pide el usuario no se puede hacer ahora |

Las dos muestran un mensaje al usuario y **deshacen** todo lo que el método hubiera cambiado.

Importamos `UserError` junto a `ValidationError`:

```python
from odoo.exceptions import UserError, ValidationError
```

Y completamos los métodos. Cada uno comprueba el estado de partida; además, «Empezar» exige que haya un desarrollador asignado, y «Aprobar» guarda la fecha de fin:

```python
    # ---------- Botones del flujo de estados ----------
    def action_start(self):
        for task in self:
            if task.state != 'draft':
                raise UserError("Solo se puede empezar una tarea en borrador.")
            if not task.developer_id:
                raise UserError("Asigna un desarrollador antes de empezar la tarea.")
            task.state = 'in_progress'
            task.start_date = fields.Datetime.now()

    def action_send_review(self):
        for task in self:
            if task.state != 'in_progress':
                raise UserError("Solo se puede enviar a revisión una tarea en curso.")
            task.state = 'review'

    def action_approve(self):
        for task in self:
            if task.state != 'review':
                raise UserError("Solo se puede aprobar una tarea en revisión.")
            task.state = 'done'
            task.end_date = fields.Datetime.now()

    def action_reject(self):
        for task in self:
            if task.state != 'review':
                raise UserError("Solo se puede rechazar una tarea en revisión.")
            task.state = 'in_progress'

    def action_cancel(self):
        for task in self:
            if task.state == 'done':
                raise UserError("No se puede cancelar una tarea que ya está hecha.")
            task.state = 'cancelled'

    def action_draft(self):
        for task in self:
            task.state = 'draft'
```

!!! note "¿Por qué «Empezar» cambia la fecha de inicio?"
    La fecha de inicio se rellena al **crear** la tarea, pero la tarea puede quedarse días en borrador. Al pulsar «Empezar» guardamos cuándo empezó **de verdad**. Además evita un problema: si la fecha de inicio estuviera en el futuro, al aprobar (fin = ahora) saltaría la validación «la fecha de fin no puede ser anterior a la de inicio» del apartado *Validaciones y Valores por Defecto*.

Pruébalo: crea una tarea **sin desarrollador** y pulsa «Empezar».

<figure markdown="span" align="center">
  ![Error de usuario al empezar una tarea](./imgs/ejemploT/35_ErrorUsuarioTarea.png){ width="80%" }
  <figcaption>UserError: la operación no se hace y el usuario ve el motivo</figcaption>
</figure>

<figure markdown="span" align="center">
  ![Lista de tareas con estados](./imgs/ejemploT/36_ListaTareasEstados.png){ width="80%" }
  <figcaption>La lista con el estado como etiqueta de color</figcaption>
</figure>

!!! tip "¿Y el kanban agrupado por estado?"
    Podrías agrupar el kanban por `state` y mover las tarjetas entre columnas. Pero, igual que la barra clicable, **arrastrar se salta los botones**: escribe el estado directamente. Por eso dejamos el kanban agrupado por sprint.

## Botones Inteligentes (*Smart Buttons*)

Los **botones inteligentes** son los botones con icono y contador que aparecen arriba en muchos formularios de Odoo (por ejemplo, «Oportunidades 3» en un contacto). Muestran un dato relacionado y, al pulsarlos, abren esos registros.

Vamos a poner en el formulario del **proyecto** un botón «Tareas» con el número de tareas que abre solo las de ese proyecto.

### El Contador

En `models/project.py`, un campo computado (sin `store`, como el estado del sprint) que cuenta las tareas:

```python
    task_count = fields.Integer(
        string="Nº de tareas",
        compute="_compute_task_count")

    @api.depends('task_ids')
    def _compute_task_count(self):
        for project in self:
            project.task_count = len(project.task_ids)
```

### El Método que Abre las Tareas

Un método de botón puede **devolver una acción**: un diccionario con lo mismo que ponemos en un `ir.actions.act_window` del XML. Odoo la ejecuta y abre la vista:

```python
    def action_view_tasks(self):
        self.ensure_one()
        return {
            'type': 'ir.actions.act_window',
            'name': "Tareas",
            'res_model': 'tasks_sergio.task',
            'view_mode': 'list,kanban,form',
            'domain': [('project_id', '=', self.id)],
            'context': {'default_project_id': self.id},
        }
```

- `self.ensure_one()`: aquí usamos `self.id`, que solo tiene sentido con **un** registro. Si `self` tuviera varios, lanza un error claro en lugar de fallar de forma extraña
- `domain`: solo las tareas de este proyecto
- `context` con `default_project_id`: las tareas que se creen desde ahí ya tendrán puesto el proyecto (lo mismo que hicimos en la acción de desarrolladores del apartado de herencia)

### El Botón en el Formulario

Los botones inteligentes van en un `<div>` con `name="button_box"`, **al principio** de `<sheet>`:

```xml
        <sheet>
          <div class="oe_button_box" name="button_box">
            <button name="action_view_tasks" type="object"
                    class="oe_stat_button" icon="checklist">
              <field name="task_count" string="Tareas" widget="statinfo"/>
            </button>
          </div>
          <group>
            <field name="name"/>
            ...
```

- `class="oe_stat_button"`: le da el aspecto de botón inteligente
- `icon`: el nombre de un icono de **Material Symbols**, la colección de iconos de Google que usa Odoo 20
- `widget="statinfo"`: muestra el número con el texto de `string` encima

Aunque lo escribimos dentro de `<sheet>`, en Odoo 20 los botones inteligentes se muestran **en la barra superior**, junto a la ruta de navegación.

<figure markdown="span" align="center">
  ![Botón inteligente en el proyecto](./imgs/ejemploT/37_BotonInteligenteProyecto.png){ width="80%" }
  <figcaption>El botón inteligente «Tareas» en el formulario del proyecto</figcaption>
</figure>

<figure markdown="span" align="center">
  ![Tareas abiertas desde el proyecto](./imgs/ejemploT/38_TareasDesdeProyecto.png){ width="80%" }
  <figcaption>Al pulsarlo se abren solo las tareas de ese proyecto</figcaption>
</figure>

!!! warning "Iconos: ya no se usa Font Awesome"
    En versiones anteriores los iconos se escribían `icon="fa-tasks"` (Font Awesome). En Odoo 20 se usan los nombres de **Material Symbols**: `checklist`, `calendar_today`, `groups`, `receipt_long`, `restaurant`, `star`… Busca el nombre en [fonts.google.com/icons](https://fonts.google.com/icons).

    Odoo solo incluye **una parte** de esos iconos. Si el nombre no existe o no está incluido (por ejemplo, `kitchen`), el botón sale **sin icono y sin ningún error**: prueba con otro.

??? note "Código completo de la sesión"
    **`models/task.py`**
    ```python
    import logging

    from odoo import api, fields, models
    from odoo.exceptions import UserError, ValidationError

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

        state = fields.Selection(
            selection=[
                ('draft', 'Borrador'),
                ('in_progress', 'En curso'),
                ('review', 'En revisión'),
                ('done', 'Hecha'),
                ('cancelled', 'Cancelada'),
            ],
            string="Estado",
            default='draft',
            required=True,
            help="Fase en la que se encuentra la tarea")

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

        developer_id = fields.Many2one(
            'res.partner',
            string="Desarrollador",
            help="Desarrollador que realiza la tarea")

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

        # ---------- Botones del flujo de estados ----------
        def action_start(self):
            for task in self:
                if task.state != 'draft':
                    raise UserError("Solo se puede empezar una tarea en borrador.")
                if not task.developer_id:
                    raise UserError("Asigna un desarrollador antes de empezar la tarea.")
                task.state = 'in_progress'
                task.start_date = fields.Datetime.now()

        def action_send_review(self):
            for task in self:
                if task.state != 'in_progress':
                    raise UserError("Solo se puede enviar a revisión una tarea en curso.")
                task.state = 'review'

        def action_approve(self):
            for task in self:
                if task.state != 'review':
                    raise UserError("Solo se puede aprobar una tarea en revisión.")
                task.state = 'done'
                task.end_date = fields.Datetime.now()

        def action_reject(self):
            for task in self:
                if task.state != 'review':
                    raise UserError("Solo se puede rechazar una tarea en revisión.")
                task.state = 'in_progress'

        def action_cancel(self):
            for task in self:
                if task.state == 'done':
                    raise UserError("No se puede cancelar una tarea que ya está hecha.")
                task.state = 'cancelled'

        def action_draft(self):
            for task in self:
                task.state = 'draft'
    ```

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

        task_count = fields.Integer(
            string="Nº de tareas",
            compute="_compute_task_count")

        @api.depends('task_ids')
        def _compute_task_count(self):
            for project in self:
                project.task_count = len(project.task_ids)

        def action_view_tasks(self):
            self.ensure_one()
            return {
                'type': 'ir.actions.act_window',
                'name': "Tareas",
                'res_model': 'tasks_sergio.task',
                'view_mode': 'list,kanban,form',
                'domain': [('project_id', '=', self.id)],
                'context': {'default_project_id': self.id},
            }

        @api.depends('task_ids.technology_ids')
        def _compute_technology_ids(self):
            for project in self:
                technologies = self.env['tasks_sergio.technology']
                for task in project.task_ids:
                    technologies = technologies | task.technology_ids
                project.technology_ids = technologies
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
          <list decoration-muted="state in ('done', 'cancelled')"
                decoration-danger="priority == 'high' and state not in ('done', 'cancelled')">
            <field name="code" optional="show"/>
            <field name="name"/>
            <field name="project_id"/>
            <field name="sprint_id" optional="show"/>
            <field name="developer_id" optional="show"/>
            <field name="technology_ids" widget="many2many_tags" optional="hide"/>
            <field name="priority" widget="priority"/>
            <field name="state" widget="badge"
                   decoration-info="state == 'in_progress'"
                   decoration-warning="state == 'review'"
                   decoration-success="state == 'done'"/>
          </list>
        </field>
      </record>

      <record model="ir.ui.view" id="task_view_form">
        <field name="name">tasks_sergio.task.form</field>
        <field name="model">tasks_sergio.task</field>
        <field name="arch" type="xml">
          <form>
            <header>
              <button name="action_start" string="Empezar" type="object"
                      class="oe_highlight" invisible="state != 'draft'"/>
              <button name="action_send_review" string="Enviar a revisión" type="object"
                      class="oe_highlight" invisible="state != 'in_progress'"/>
              <button name="action_approve" string="Aprobar" type="object"
                      class="oe_highlight" invisible="state != 'review'"/>
              <button name="action_reject" string="Rechazar" type="object"
                      invisible="state != 'review'"/>
              <button name="action_cancel" string="Cancelar" type="object"
                      invisible="state in ('done', 'cancelled')"
                      confirm="¿Seguro que quieres cancelar la tarea?"/>
              <button name="action_draft" string="Pasar a borrador" type="object"
                      invisible="state != 'cancelled'"/>
              <field name="state" widget="statusbar"
                     statusbar_visible="draft,in_progress,review,done"/>
            </header>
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
            <filter name="pending" string="Pendientes" domain="[('state', 'not in', ['done', 'cancelled'])]"/>
            <filter name="done" string="Hechas" domain="[('state', '=', 'done')]"/>
            <separator/>
            <filter name="high_priority" string="Prioridad alta" domain="[('priority', '=', 'high')]"/>
            <!-- Agrupaciones -->
            <filter name="group_state" string="Estado" context="{'group_by': 'state'}"/>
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
                  <field name="state" widget="badge"/>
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
              <div class="oe_button_box" name="button_box">
                <button name="action_view_tasks" type="object"
                        class="oe_stat_button" icon="checklist">
                  <field name="task_count" string="Tareas" widget="statinfo"/>
                </button>
              </div>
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
        <field name="state">in_progress</field>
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

---

## 🧩 Tu Turno: Gestor de Cocina

Vas a añadir a tu restaurante las **comandas**: lo que pide una mesa. Una comanda pasa por este flujo:

**Borrador** → **Confirmada** → **Servida** → **Pagada**, con la posibilidad de cancelar.

| Botón | Desde | Pasa a |
|---|---|---|
| Confirmar | Borrador | Confirmada |
| Servir | Confirmada | Servida |
| Cobrar | Servida | Pagada |
| Cancelar | Borrador, Confirmada o Servida | Cancelada |
| Pasar a borrador | Cancelada | Borrador |

### Pasos a Realizar

1. **Modelo Comanda** (`kitchen_tunombre.order`, fichero `models/order.py`)

    | Campo | Tipo | Detalles |
    |---|---|---|
    | `name` | Char computado | «COM_» + id, como el código de los platos. Mientras no se ha guardado: «Nueva comanda» |
    | `table_number` | Integer | Mesa. Obligatorio |
    | `date` | Datetime | Obligatorio, por defecto ahora |
    | `waiter_id` | Many2one a `res.partner` | Camarero. Solo contactos con `is_waiter` |
    | `dish_ids` | Many2many a platos | Platos pedidos |
    | `total` | Float computado (`store=True`) | Suma del precio final de los platos |
    | `state` | Selection | Borrador, Confirmada, Servida, Pagada, Cancelada. Por defecto borrador |

    Añade una validación: el número de mesa debe ser mayor que cero.

    Pistas:

    - El dominio del camarero va en el propio campo: `domain=[('is_waiter', '=', True)]`
    - El total, como el precio total del menú: `sum(order.dish_ids.mapped('final_price'))`

2. **Métodos de los botones**, con su `UserError` si el estado de partida no es el correcto:

    - `action_confirm`: solo desde borrador. Además, la comanda debe tener **al menos un plato** y **todos disponibles**
    - `action_serve`: solo desde confirmada
    - `action_pay`: solo desde servida
    - `action_cancel`: desde cualquier estado **menos pagada**
    - `action_draft`: vuelve a borrador

    Pista: los platos no disponibles de la comanda son `order.dish_ids.filtered(lambda dish: not dish.available)`

3. **Vistas** (`views/order_views.xml`)

    - **Lista**: comanda, mesa, fecha, camarero, total (con **suma** al pie) y estado como `badge` (azul confirmada, naranja servida, verde pagada). Las pagadas y canceladas, en gris
    - **Formulario**: cabecera con los botones y la barra de estado (sin «Cancelada» visible siempre); el nombre como título; mesa y camarero en una columna, fecha y total en otra; y los platos debajo. «Cancelar» pide confirmación
    - **Acción** y **menú** «Comandas» directamente bajo «Cocina», antes de «Carta»

    Pista: en el formulario, la lista de platos usa la vista de lista de platos completa (con su media al pie). Para mostrar solo algunas columnas, escribe la lista **dentro** del campo:

    ```xml
          <field name="dish_ids">
            <list>
              <field name="name"/>
              <field name="category_id"/>
              <field name="final_price"/>
            </list>
          </field>
    ```

4. **Seguridad**: añade la línea del nuevo modelo a `security/ir.access.csv`.

5. **Botón inteligente en el camarero**

    En el formulario de camareros, un botón «Comandas» con el número de comandas del camarero que abre solo las suyas.

    Pistas:

    - En `res_partner.py`: un One2many `order_ids` (inverso de `waiter_id`), el contador `order_count` y el método `action_view_orders`
    - El formulario de camareros **hereda** del formulario de contactos, que ya tiene su `button_box`. No hay que crearlo: hay que **añadir dentro**:

    ```xml
      <div name="button_box" position="inside">
        <button name="action_view_orders" type="object"
                class="oe_stat_button" icon="receipt_long">
          <field name="order_count" string="Comandas" widget="statinfo"/>
        </button>
      </div>
    ```

6. **Datos de demostración**: añade un camarero y una comanda con dos platos.

7. **Actualizar y comprobar**: actualiza el módulo (modelo nuevo, vistas nuevas y seguridad).

### Datos de Prueba

Crea estas comandas y llévalas a su estado con los botones:

| Mesa | Camarero | Platos | Estado final |
|---|---|---|---|
| 3 | Marta | Ensalada César, Lasaña, Tarta de queso | Pagada |
| 5 | Marta | Croquetas, Entrecot | Servida |
| 1 | Jorge | Ensalada César, Entrecot, Tarta de queso | Confirmada |
| 7 | Marta | Lasaña | Borrador |
| 2 | Jorge | Croquetas | Cancelada |

<figure markdown="span" align="center">
  ![Lista de comandas](./imgs/ejemploT/39_ListaComandas.png){ width="80%" }
  <figcaption>Lista de comandas con el estado y el total</figcaption>
</figure>

<figure markdown="span" align="center">
  ![Formulario de comanda](./imgs/ejemploT/40_FormularioComanda.png){ width="80%" }
  <figcaption>Comanda confirmada: el siguiente paso es Servir</figcaption>
</figure>

<figure markdown="span" align="center">
  ![Botón inteligente del camarero](./imgs/ejemploT/41_CamareroComandas.png){ width="80%" }
  <figcaption>Botón inteligente «Comandas» en el formulario del camarero</figcaption>
</figure>

### Verificaciones y Resultado Esperado

| Prueba | Resultado esperado |
|---|---|
| Comanda nueva | En Borrador, con el botón **Confirmar** resaltado |
| Confirmar sin platos | Mensaje: hay que añadir al menos un plato. La comanda sigue en borrador |
| Confirmar con un plato no disponible | Mensaje de platos no disponibles |
| Confirmar → Servir → Cobrar | La barra avanza y en cada estado solo se ven los botones que tocan |
| Comanda pagada | No aparece el botón Cancelar |
| Cancelar | Pide confirmación; la comanda pasa a Cancelada, que aparece en la barra solo entonces |
| Lista de comandas | Total al pie; pagadas y canceladas en gris |
| Formulario de un camarero | Botón «Comandas» con su número; al pulsarlo, solo sus comandas |
| Nueva comanda desde ese botón | El camarero ya viene puesto |

!!!question "Preguntas para Reflexionar"

    1. Si el botón «Cobrar» solo se ve en las comandas servidas, ¿por qué `action_pay` vuelve a comprobar el estado?
    2. ¿Qué diferencia hay entre lanzar un `UserError` en `action_confirm` y un `ValidationError` en un `@api.constrains`? ¿Cuál usarías para «una comanda no puede tener mesa 0»? ¿Y para «no se puede confirmar sin platos»?
    3. ¿Por qué el total de la comanda lleva `store=True` y el contador de comandas del camarero no?
    4. Con un Many2many no se puede pedir **dos veces** el mismo plato. ¿Cómo lo resolverías? (Pista: piensa en las líneas de una factura.)

## Enlaces de interés

- [Documentación oficial: Server framework 101 - Ready For Some Action? (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/09_actions.html)
- [Documentación oficial: Cabecera del formulario y barra de estado (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-header)
- [Documentación oficial: Botones (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-button)
- [Documentación oficial: Acciones de ventana (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/actions.html)
- [Documentación oficial: Excepciones del ORM (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#reference-exceptions)
- [Google Fonts: Material Symbols (buscador de iconos)](https://fonts.google.com/icons)
