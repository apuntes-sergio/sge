---
title: Grupos y Seguridad
description: Grupos de usuarios, privilegios, permisos con dominio en ir.access.csv y botones y menús por grupo en Odoo 20
---

# Grupos y Seguridad

Hasta ahora **todos** los usuarios internos pueden hacer **todo** en nuestro módulo: crear sprints, borrar proyectos, aprobar sus propias tareas… En el apartado *Creación de un Modelo Básico* dimos permiso completo a `base.group_user` (todos los empleados) porque solo queríamos que el módulo funcionara. En una empresa real no es así: cada persona tiene un **rol** y solo puede hacer lo que le corresponde.

En este apartado vamos a:

- Crear **grupos** propios: **Usuario** y **Administrador**
- Dar a cada grupo **permisos distintos** por modelo
- Hacer que un usuario **solo vea sus propias tareas**, con la columna `domain` de `ir.access.csv` (la gran novedad de Odoo 20)
- Ocultar **botones y menús** según el grupo
- Comprobar el grupo **en Python**
- Probarlo todo con un **segundo usuario**

El reparto de permisos que vamos a programar:

| | Usuario | Administrador |
|---|---|---|
| Tareas | Ver, crear y modificar **solo las suyas**. No puede borrar | Todo |
| Sprints, proyectos y tecnologías | Solo ver | Todo |
| Aprobar o rechazar tareas | No | Sí |
| Mover tareas pendientes (asistente) | No | Sí |
| Menús Tecnologías y Desarrolladores | No los ve | Sí |

## Cómo Funciona la Seguridad en Odoo 20

Odoo comprueba los permisos en **dos niveles**:

1. **Grupos** (`res.groups`): conjuntos de usuarios. Un usuario puede estar en varios grupos
2. **Accesos** (`ir.access`): qué **operaciones** (crear, leer, modificar, borrar) puede hacer cada grupo sobre cada **modelo** y, opcionalmente, sobre **qué registros** (dominio)

!!! note "Qué ha cambiado respecto a versiones anteriores"
    Hasta Odoo 19 había dos ficheros: `ir.model.access.csv` (permisos por modelo) y las **reglas de registro** (`ir.rule`, en XML) para limitar los registros. En Odoo 20 las dos cosas están en **un único fichero**, `ir.access.csv`, gracias a la columna `domain`. Si buscas ayuda en Internet y ves `ir.rule` o `perm_read`, es código de versiones anteriores y **no funciona** en Odoo 20.

Recordemos las columnas de `ir.access.csv`, que ya conocemos:

| Columna | Significado |
|---|---|
| `id` | Identificador XML de la línea |
| `name` | Descripción |
| `model_id` | El modelo (`tasks_sergio.task`) |
| `group_id/id` | El grupo al que se da el permiso |
| `operation` | Las letras de `crud` que se permiten: `c` crear, `r` leer, `u` modificar, `d` borrar. Por ejemplo `r` (solo leer) o `cru` (todo menos borrar) |
| `domain` | **Opcional**. Solo se permite la operación sobre los registros que cumplan este dominio |

### Cómo se Combinan las Líneas

- Las líneas **con grupo** son **permisos**: se **suman**. Si un usuario está en varios grupos, puede hacer lo que permita **cualquiera** de ellos
- Las líneas **sin grupo** son **restricciones**: se aplican a **todos** y **recortan** lo que permiten los grupos. Por eso, como vimos en el apartado *Creación de un Modelo Básico*, nunca hay que dejar el grupo vacío pensando que es «para todos»
- Si ninguna línea da permiso a un usuario para una operación, **no puede hacerla**

## Crear los Grupos

Los grupos se crean con datos XML. Creamos `security/security.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
  <!-- Privilegio: agrupa los grupos de la aplicación en la ficha del usuario -->
  <record model="res.groups.privilege" id="privilege_tasks">
    <field name="name">Tareas Sergio</field>
    <field name="category_id" ref="base.module_category_productivity"/>
  </record>

  <!-- Grupo Usuario: trabaja con sus tareas -->
  <record model="res.groups" id="group_tasks_user">
    <field name="name">Usuario</field>
    <field name="sequence">10</field>
    <field name="privilege_id" ref="privilege_tasks"/>
    <field name="implied_ids" eval="[Command.link(ref('base.group_user'))]"/>
  </record>

  <!-- Grupo Administrador: gestiona todo -->
  <record model="res.groups" id="group_tasks_manager">
    <field name="name">Administrador</field>
    <field name="sequence">20</field>
    <field name="privilege_id" ref="privilege_tasks"/>
    <field name="implied_ids" eval="[Command.link(ref('group_tasks_user'))]"/>
    <field name="user_ids" eval="[Command.link(ref('base.user_admin'))]"/>
  </record>
</odoo>
```

Vamos por partes:

- **Privilegio** (`res.groups.privilege`, nuevo en Odoo 20): agrupa los grupos de una aplicación. En la ficha del usuario aparece como **un desplegable** («Tareas Sergio») para elegir **uno** de sus grupos. `category_id` indica en qué sección de la ficha sale (aquí, *Productividad*)
- **Grupo** (`res.groups`):
    - `name`: lo que se ve en el desplegable
    - `sequence`: el orden en el desplegable
    - `privilege_id`: el privilegio al que pertenece
    - `implied_ids`: los grupos que se obtienen **automáticamente** al pertenecer a este. Un Usuario es también usuario interno (`base.group_user`), y un Administrador es también Usuario. Así el Administrador **hereda** todos los permisos del Usuario y solo hay que añadirle lo que tiene de más
    - `user_ids` (solo en Administrador): metemos al usuario administrador (`base.user_admin`) en el grupo para no perder el acceso al instalar

!!! warning "Nombres de Odoo 20"
    En versiones anteriores los grupos usaban `category_id` (en lugar de `privilege_id`) y los usuarios `groups_id` (en lugar de `group_ids`). Con los nombres antiguos, el módulo no se instala.

En el manifest, `security.xml` va **antes** que `ir.access.csv`, porque el CSV usa los grupos:

```python
    'data': [
        'security/security.xml',
        'security/ir.access.csv',
        ...
```

## Los Permisos por Grupo

Sustituimos **todo** `security/ir.access.csv` por:

```
id,name,model_id,group_id/id,operation,domain
access_task_user,tasks_sergio.task usuario,tasks_sergio.task,group_tasks_user,cru,"[('user_id', '=', user.id)]"
access_task_manager,tasks_sergio.task administrador,tasks_sergio.task,group_tasks_manager,crud,
access_sprint_user,tasks_sergio.sprint usuario,tasks_sergio.sprint,group_tasks_user,r,
access_sprint_manager,tasks_sergio.sprint administrador,tasks_sergio.sprint,group_tasks_manager,crud,
access_project_user,tasks_sergio.project usuario,tasks_sergio.project,group_tasks_user,r,
access_project_manager,tasks_sergio.project administrador,tasks_sergio.project,group_tasks_manager,crud,
access_technology_user,tasks_sergio.technology usuario,tasks_sergio.technology,group_tasks_user,r,
access_technology_manager,tasks_sergio.technology administrador,tasks_sergio.technology,group_tasks_manager,crud,
access_move_tasks_wizard_manager,tasks_sergio.move.tasks.wizard administrador,tasks_sergio.move.tasks.wizard,group_tasks_manager,crud,
```

- En `group_id/id` ya no aparece `base.group_user`, sino **nuestros** grupos. Como son de nuestro módulo, basta con `group_tasks_user` (sin `tasks_sergio.` delante)
- Para cada modelo hay **dos líneas**: lo que puede el Usuario y lo que puede el Administrador
- El asistente de mover tareas solo tiene línea para el Administrador: un Usuario no puede ni abrirlo

### Solo sus Tareas: la Columna `domain`

La línea clave es la del Usuario sobre las tareas:

```
access_task_user,tasks_sergio.task usuario,tasks_sergio.task,group_tasks_user,cru,"[('user_id', '=', user.id)]"
```

- `cru`: puede crear, leer y modificar, pero **no borrar**
- El dominio `[('user_id', '=', user.id)]`: solo las tareas cuyo **Responsable** es él. `user` es el usuario que ha iniciado sesión
- El dominio va **entre comillas dobles**, porque contiene comas y en un CSV la coma separa columnas

El Administrador tiene una línea sobre las tareas **sin dominio**. Como los permisos se **suman** y el Administrador también es Usuario, ve las suyas **más** todas las demás: es decir, todas.

!!! tip "Variables que se pueden usar en el dominio"
    `user` (el usuario actual: `user.id`, `user.partner_id.id`…), `company_id` y `company_ids` (la empresa activa y las permitidas) y `time`.

## Botones y Menús por Grupo

### El Atributo `groups`

Cualquier elemento de una vista (un botón, un campo, una página…) o un menú puede llevar `groups`: solo lo ven los usuarios de esos grupos.

En la cabecera de la tarea (`views/task_views.xml`), solo el Administrador ve «Aprobar» y «Rechazar»:

```xml
          <button name="action_approve" string="Aprobar" type="object"
                  class="oe_highlight" invisible="state != 'review'"
                  groups="tasks_sergio.group_tasks_manager"/>
          <button name="action_reject" string="Rechazar" type="object"
                  invisible="state != 'review'"
                  groups="tasks_sergio.group_tasks_manager"/>
```

Lo mismo con el botón del asistente en el sprint (`views/sprint_views.xml`):

```xml
          <button name="%(move_tasks_wizard_action)d" string="Mover tareas pendientes"
                  type="action" class="oe_highlight"
                  invisible="status == 'planned'"
                  groups="tasks_sergio.group_tasks_manager"/>
```

Y en los menús (`views/menus.xml`): la aplicación solo la ven los Usuarios (y por tanto los Administradores), y Tecnologías y Desarrolladores solo los Administradores:

```xml
  <menuitem name="Tareas Sergio" id="menu_root" sequence="1"
            groups="group_tasks_user"/>
  ...
  <menuitem name="Tecnologías" id="menu_technologies" parent="menu_management"
            action="technology_action" sequence="30"
            groups="group_tasks_manager"/>
  <menuitem name="Desarrolladores" id="menu_developers" parent="menu_management"
            action="developer_action" sequence="40"
            groups="group_tasks_manager"/>
```

!!! note "En las vistas, el grupo con el nombre del módulo"
    En los ficheros de **datos** del propio módulo (menús, CSV) basta con `group_tasks_manager`. En los atributos `groups` de las **vistas** lo escribimos completo, `tasks_sergio.group_tasks_manager`, que funciona en todos los casos.

### Ocultar no es Proteger

Es la misma idea que vimos con `invisible` en el apartado *Botones y Estados*: `groups` **oculta** el botón, pero el método `action_approve` se puede seguir llamando por otras vías. Por eso lo comprobamos **también en Python** con `has_group`:

```python
    # ---------- Botones del flujo de estados ----------
    def _check_manager(self):
        if not self.env.user.has_group('tasks_sergio.group_tasks_manager'):
            raise UserError("Solo un administrador puede aprobar o rechazar tareas.")
```

Y lo llamamos al principio de los dos métodos:

```python
    def action_approve(self):
        self._check_manager()
        for task in self:
            ...

    def action_reject(self):
        self._check_manager()
        for task in self:
            ...
```

- `self.env.user`: el usuario que ha iniciado sesión
- `has_group('modulo.id_xml_del_grupo')`: `True` si pertenece al grupo (directamente o a través de `implied_ids`)
- `_check_manager` empieza por `_`: es un método **privado**, que no se puede llamar desde un botón ni desde fuera. Es lo habitual para métodos auxiliares

Con los menús pasa lo mismo: ocultar «Desarrolladores» no impide abrir los contactos por otra vía. Lo que de verdad protege los datos son las líneas de `ir.access.csv`.

## Probarlo con Otro Usuario

Actualiza el módulo. El administrador ya está en el grupo Administrador (por el `user_ids` del XML).

!!! warning "Los demás usuarios pierden el acceso"
    Hasta ahora bastaba con ser usuario interno. Ahora hay que estar en uno de nuestros grupos: si ya tenías otros usuarios creados, **dejarán de ver** la aplicación hasta que les asignes un grupo.

Crea un usuario de prueba en **Ajustes → Usuarios y compañías → Usuarios → Nuevo**:

- Nombre: *Laura Martín*, usuario: *laura*
- En la sección *Productividad*, **Tareas Sergio: Usuario**
- Guarda y, en el menú ⚙ (Acción), **Cambiar contraseña** para ponerle una contraseña

<figure markdown="span" align="center">
  ![Usuario con el grupo Usuario](./imgs/ejemploT/48_UsuarioGrupos.png){ width="80%" }
  <figcaption>El privilegio «Tareas Sergio» aparece como desplegable en la ficha del usuario</figcaption>
</figure>

Como administrador, pon a Laura como **Responsable** de un par de tareas (una de ellas en revisión). Después cierra la sesión y entra como Laura (mejor en una ventana de incógnito, así tienes las dos sesiones abiertas a la vez).

<figure markdown="span" align="center">
  ![Lista de tareas de Laura](./imgs/ejemploT/49_TareasUsuario.png){ width="80%" }
  <figcaption>Laura solo ve las tareas de las que es responsable</figcaption>
</figure>

<figure markdown="span" align="center">
  ![Tarea en revisión vista por Laura](./imgs/ejemploT/50_TareaRevisionUsuario.png){ width="80%" }
  <figcaption>Ni «Aprobar» ni «Rechazar», y en el menú faltan Tecnologías y Desarrolladores</figcaption>
</figure>

### Ver los Permisos desde Odoo

Con el **modo desarrollador** activado, en **Ajustes → Técnico → Seguridad → Permisos de acceso** están todas las líneas de `ir.access` de todos los módulos. Busca `tasks_sergio` para ver las nuestras:

<figure markdown="span" align="center">
  ![Permisos de acceso del módulo](./imgs/ejemploT/51_PermisosAcceso.png){ width="80%" }
  <figcaption>Las líneas de ir.access.csv: operaciones, dominio y tipo (permiso o restricción)</figcaption>
</figure>

La columna **Tipo** distingue *Permission* (con grupo) de *Restriction* (sin grupo).

!!! tip "Si algo no se ve"
    Cuando un usuario no tiene permiso para leer un modelo, Odoo muestra un mensaje que indica **qué grupos sí lo tienen**. Es la mejor pista para saber qué línea falta en `ir.access.csv`.

??? note "Código completo de la sesión"
    **`security/security.xml`**
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <odoo>
      <!-- Privilegio: agrupa los grupos de la aplicación en la ficha del usuario -->
      <record model="res.groups.privilege" id="privilege_tasks">
        <field name="name">Tareas Sergio</field>
        <field name="category_id" ref="base.module_category_productivity"/>
      </record>

      <!-- Grupo Usuario: trabaja con sus tareas -->
      <record model="res.groups" id="group_tasks_user">
        <field name="name">Usuario</field>
        <field name="sequence">10</field>
        <field name="privilege_id" ref="privilege_tasks"/>
        <field name="implied_ids" eval="[Command.link(ref('base.group_user'))]"/>
      </record>

      <!-- Grupo Administrador: gestiona todo -->
      <record model="res.groups" id="group_tasks_manager">
        <field name="name">Administrador</field>
        <field name="sequence">20</field>
        <field name="privilege_id" ref="privilege_tasks"/>
        <field name="implied_ids" eval="[Command.link(ref('group_tasks_user'))]"/>
        <field name="user_ids" eval="[Command.link(ref('base.user_admin'))]"/>
      </record>
    </odoo>
    ```

    **`security/ir.access.csv`**
    ```
    id,name,model_id,group_id/id,operation,domain
    access_task_user,tasks_sergio.task usuario,tasks_sergio.task,group_tasks_user,cru,"[('user_id', '=', user.id)]"
    access_task_manager,tasks_sergio.task administrador,tasks_sergio.task,group_tasks_manager,crud,
    access_sprint_user,tasks_sergio.sprint usuario,tasks_sergio.sprint,group_tasks_user,r,
    access_sprint_manager,tasks_sergio.sprint administrador,tasks_sergio.sprint,group_tasks_manager,crud,
    access_project_user,tasks_sergio.project usuario,tasks_sergio.project,group_tasks_user,r,
    access_project_manager,tasks_sergio.project administrador,tasks_sergio.project,group_tasks_manager,crud,
    access_technology_user,tasks_sergio.technology usuario,tasks_sergio.technology,group_tasks_user,r,
    access_technology_manager,tasks_sergio.technology administrador,tasks_sergio.technology,group_tasks_manager,crud,
    access_move_tasks_wizard_manager,tasks_sergio.move.tasks.wizard administrador,tasks_sergio.move.tasks.wizard,group_tasks_manager,crud,
    ```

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
        def _check_manager(self):
            if not self.env.user.has_group('tasks_sergio.group_tasks_manager'):
                raise UserError("Solo un administrador puede aprobar o rechazar tareas.")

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
            self._check_manager()
            for task in self:
                if task.state != 'review':
                    raise UserError("Solo se puede aprobar una tarea en revisión.")
                task.state = 'done'
                task.end_date = fields.Datetime.now()

        def action_reject(self):
            self._check_manager()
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
                      class="oe_highlight" invisible="state != 'review'"
                      groups="tasks_sergio.group_tasks_manager"/>
              <button name="action_reject" string="Rechazar" type="object"
                      invisible="state != 'review'"
                      groups="tasks_sergio.group_tasks_manager"/>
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
            <header>
              <button name="%(move_tasks_wizard_action)d" string="Mover tareas pendientes"
                      type="action" class="oe_highlight"
                      invisible="status == 'planned'"
                      groups="tasks_sergio.group_tasks_manager"/>
            </header>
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

    **`views/menus.xml`**
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <odoo>
      <!-- ==================== MENÚS ==================== -->
      <menuitem name="Tareas Sergio" id="menu_root" sequence="1"
                groups="group_tasks_user"/>
      <menuitem name="Gestión" id="menu_management" parent="menu_root"/>
      <menuitem name="Proyectos" id="menu_projects" parent="menu_management"
                action="project_action" sequence="5"/>
      <menuitem name="Tareas" id="menu_tasks" parent="menu_management"
                action="task_action" sequence="10"/>
      <menuitem name="Sprints" id="menu_sprints" parent="menu_management"
                action="sprint_action" sequence="20"/>
      <menuitem name="Tecnologías" id="menu_technologies" parent="menu_management"
                action="technology_action" sequence="30"
                groups="group_tasks_manager"/>
      <menuitem name="Desarrolladores" id="menu_developers" parent="menu_management"
                action="developer_action" sequence="40"
                groups="group_tasks_manager"/>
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
            'security/security.xml',
            'security/ir.access.csv',
            'data/res_partner_category_data.xml',
            'views/project_views.xml',
            'views/task_views.xml',
            'wizards/move_tasks_wizard_views.xml',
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

Vas a separar en tu restaurante lo que puede hacer un **Camarero** de lo que puede hacer el **Encargado**:

| | Camarero | Encargado |
|---|---|---|
| Comandas | Ver, crear y modificar **solo las que ha creado él**. No puede borrar | Todo |
| Platos, categorías, menús, ingredientes y chefs | Solo ver | Todo |
| Cobrar una comanda | No | Sí |
| Aplicar descuento (asistente) | No | Sí |
| Menú Personal (camareros) | No lo ve | Sí |

### Pasos a Realizar

1. **Grupos** (`security/security.xml`)

    Un privilegio «Cocina» (en *Productividad*) con dos grupos:

    - **Camarero**: implica `base.group_user`
    - **Encargado**: implica Camarero e incluye al usuario administrador

    Añádelo al manifest **antes** de `ir.access.csv`.

2. **Permisos** (`security/ir.access.csv`)

    Sustituye todas las líneas de `base.group_user` por dos líneas por modelo (Camarero y Encargado), según la tabla. El asistente de descuento, solo para el Encargado.

    Pista: no hace falta un campo nuevo para saber quién creó una comanda. Todos los modelos tienen el campo automático `create_uid` (el usuario que creó el registro): `"[('create_uid', '=', user.id)]"`

3. **Botones**: «Cobrar» y «Aplicar descuento» solo para el Encargado (`groups="kitchen_tunombre.group_kitchen_manager"`).

4. **Python**: `action_pay` comprueba que el usuario es Encargado; si no, `UserError` «Solo el encargado puede cobrar las comandas».

5. **Menús**: «Cocina» para el grupo Camarero y «Personal» solo para el Encargado.

6. **Actualizar y comprobar**: crea un usuario de prueba con **Cocina: Camarero**.

### Verificaciones y Resultado Esperado

Con el usuario **Camarero**:

| Prueba | Resultado esperado |
|---|---|
| Menú de la aplicación | Se ven Comandas y Carta, pero no Personal |
| Lista de comandas | Solo las que ha creado este usuario |
| Crear una comanda y confirmarla y servirla | Funciona |
| Comanda servida | No aparece «Cobrar» ni «Aplicar descuento»; solo «Cancelar» |
| Abrir un plato | Se ve, pero no se puede modificar ni crear uno nuevo |
| Borrar una comanda | No aparece la opción (o da error de permisos) |

Con el **administrador** (Encargado):

| Prueba | Resultado esperado |
|---|---|
| Lista de comandas | Todas, también las del camarero |
| Comanda servida del camarero | Aparecen «Cobrar» y «Aplicar descuento» y funcionan |
| Ajustes → Técnico → Seguridad → Permisos de acceso, buscando `kitchen_tunombre` | Tus líneas, con el dominio en la de comandas del Camarero |

<figure markdown="span" align="center">
  ![Comandas del camarero](./imgs/ejemploT/52_ComandasCamarero.png){ width="80%" }
  <figcaption>El camarero solo ve sus comandas y no tiene el menú Personal</figcaption>
</figure>

<figure markdown="span" align="center">
  ![Comanda servida vista por el camarero](./imgs/ejemploT/53_ComandaCamareroSinCobrar.png){ width="80%" }
  <figcaption>Comanda servida: el camarero no puede cobrar ni aplicar descuentos</figcaption>
</figure>

!!!question "Preguntas para Reflexionar"

    1. El Encargado no tiene ninguna línea con dominio sobre las comandas del Camarero. ¿Por qué ve también las comandas de los camareros?
    2. Si quitas `groups` del botón «Cobrar» pero dejas la comprobación en Python, ¿qué ve y qué consigue el camarero? ¿Y al revés?
    3. ¿Qué pasaría si escribieras la línea de comandas del Camarero **sin** grupo (columna vacía) y con el dominio de `create_uid`?
    4. ¿Por qué el grupo Encargado implica Camarero en lugar de repetir todos sus permisos?

## Enlaces de interés

- [Documentación oficial: Seguridad en Odoo (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/security.html)
- [Documentación oficial: Server framework 101 - Security, A Brief Introduction (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/04_securityintro.html)
