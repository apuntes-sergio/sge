---
title: Asistentes (Wizards)
description: Ventanas emergentes con TransientModel, acciones con target new y botones de tipo action en Odoo 20
---

# Asistentes (Wizards)

En el apartado anterior los botones hacían su trabajo **sin preguntar nada**: «Empezar» o «Aprobar» no necesitan datos. Pero muchas operaciones sí los necesitan: ¿a qué sprint muevo las tareas?, ¿qué descuento aplico y por qué? Para eso Odoo usa los **asistentes** (en inglés, *wizards*): una **ventana emergente** con unos pocos campos y un botón que ejecuta la operación.

En este apartado vamos a:

- Crear un modelo **temporal** con `TransientModel`
- Mostrarlo como **ventana emergente** con una acción `target="new"`
- Abrirlo desde un botón de tipo **`action`**
- Saber **desde qué registro** se abrió (`active_id`)
- Ejecutar la operación sobre los registros reales y **cerrar** la ventana

Nuestro ejemplo: cuando un sprint termina, quedan tareas sin acabar. El asistente **«Mover tareas pendientes»** las pasa al sprint que elijamos, proponiendo el siguiente del proyecto.

## Modelos Temporales: `TransientModel`

Hasta ahora todos nuestros modelos heredaban de `models.Model`: sus registros se guardan **para siempre**. Los datos de un asistente solo sirven mientras la ventana está abierta. Para eso existe `models.TransientModel`:

| | `models.Model` | `models.TransientModel` |
|---|---|---|
| Se guarda en la base de datos | Sí | Sí, pero **temporalmente** |
| Se borra | Cuando lo borra el usuario | **Solo**: Odoo limpia los registros viejos cada cierto tiempo |
| Uso | Datos del negocio (tareas, platos…) | Asistentes y ventanas de un solo uso |

Por lo demás se programa **igual**: campos, computados, `@api.depends`, métodos…

### Dónde Va el Código

Por convención, los asistentes van en una carpeta propia, **`wizards/`**, con el Python y la vista juntos:

```
tasks_sergio/
├── __init__.py
├── models/
├── views/
└── wizards/
    ├── __init__.py
    ├── move_tasks_wizard.py
    └── move_tasks_wizard_views.xml
```

Como es una carpeta nueva de Python, hay que importarla en el `__init__.py` **principal** del módulo:

```python
from . import models
from . import wizards
```

Y en `wizards/__init__.py`:

```python
from . import move_tasks_wizard
```

## El Modelo del Asistente

`wizards/move_tasks_wizard.py`:

```python
from odoo import api, fields, models
from odoo.exceptions import UserError


class MoveTasksWizard(models.TransientModel):
    _name = 'tasks_sergio.move.tasks.wizard'
    _description = 'Asistente para mover las tareas pendientes de un sprint'

    sprint_id = fields.Many2one(
        'tasks_sergio.sprint',
        string="Sprint actual",
        required=True,
        default=lambda self: self.env.context.get('active_id'))

    project_id = fields.Many2one(
        'tasks_sergio.project',
        string="Proyecto",
        related='sprint_id.project_id')

    next_sprint_id = fields.Many2one(
        'tasks_sergio.sprint',
        string="Mover al sprint",
        compute="_compute_next_sprint_id",
        store=True,
        readonly=False,
        help="Se propone el siguiente sprint del proyecto; se puede cambiar")

    task_ids = fields.Many2many(
        'tasks_sergio.task',
        string="Tareas pendientes",
        compute="_compute_task_ids")

    @api.depends('sprint_id')
    def _compute_next_sprint_id(self):
        for wizard in self:
            wizard.next_sprint_id = self.env['tasks_sergio.sprint'].search(
                [('project_id', '=', wizard.sprint_id.project_id.id),
                 ('start_date', '>', wizard.sprint_id.start_date)],
                order='start_date', limit=1)

    @api.depends('sprint_id')
    def _compute_task_ids(self):
        for wizard in self:
            wizard.task_ids = wizard.sprint_id.task_ids.filtered(
                lambda task: task.state not in ('done', 'cancelled'))

    def action_move_tasks(self):
        self.ensure_one()
        if not self.next_sprint_id:
            raise UserError("Elige el sprint al que mover las tareas.")
        if not self.task_ids:
            raise UserError("Este sprint no tiene tareas pendientes.")
        if self.next_sprint_id == self.sprint_id:
            raise UserError("Elige un sprint distinto del actual.")
        self.task_ids.write({'sprint_id': self.next_sprint_id.id})
```

Vamos por partes.

### El Registro desde el que se Abre: `active_id`

Cuando un botón abre una acción, Odoo añade al **contexto** el registro desde el que se pulsó:

- `active_model`: el modelo (`tasks_sergio.sprint`)
- `active_id`: el id del registro (el sprint abierto)

Lo usamos como **valor por defecto** de `sprint_id`, igual que los `default` del apartado *Validaciones y Valores por Defecto*:

```python
    sprint_id = fields.Many2one(
        ...
        default=lambda self: self.env.context.get('active_id'))
```

Así el asistente se abre ya con el sprint puesto, sin que el usuario tenga que elegirlo.

### Los Campos Calculados

- `project_id`: un campo **relacionado** (como los del apartado *Campos Computados Relacionales*). Lo necesitamos en la vista para filtrar los sprints del mismo proyecto
- `next_sprint_id`: computado **editable** (`store=True, readonly=False`), el mismo patrón que el sprint de la tarea: el asistente **propone** el siguiente sprint del proyecto (el primero que empieza después del actual) y el usuario puede cambiarlo
- `task_ids`: las tareas del sprint que **no** están hechas ni canceladas. Usamos `filtered`, que ya conocemos del apartado anterior

!!! warning "¿Por qué `next_sprint_id` no es `required=True`?"
    Un computado almacenado se calcula **después** de crear el registro. Si lo marcamos obligatorio en Python y alguien crea el asistente sin darle valor (desde código, por ejemplo), la base de datos rechaza el registro vacío antes de que Odoo llegue a calcularlo: `null value in column "next_sprint_id" violates not-null constraint`. Por eso lo hacemos obligatorio **en la vista** (`required="1"`) y lo comprobamos en el método.

### El Método que Hace el Trabajo

```python
    def action_move_tasks(self):
        self.ensure_one()
        if not self.next_sprint_id:
            raise UserError("Elige el sprint al que mover las tareas.")
        if not self.task_ids:
            raise UserError("Este sprint no tiene tareas pendientes.")
        if self.next_sprint_id == self.sprint_id:
            raise UserError("Elige un sprint distinto del actual.")
        self.task_ids.write({'sprint_id': self.next_sprint_id.id})
```

- `self` es el **asistente** (uno solo: `ensure_one`), no el sprint. Los registros reales se alcanzan a través de sus campos: `self.sprint_id`, `self.task_ids`
- Las comprobaciones con `UserError`, como en los botones del apartado anterior
- `write` cambia el sprint de **todas** las tareas de una vez, sin bucle: `write` funciona sobre un conjunto de registros completo

El método no devuelve nada. Cuando un botón de una ventana emergente termina sin devolver una acción, Odoo **cierra la ventana** y recarga el formulario de debajo.

## La Vista y la Acción del Asistente

`wizards/move_tasks_wizard_views.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
  <record model="ir.ui.view" id="move_tasks_wizard_view_form">
    <field name="name">tasks_sergio.move.tasks.wizard.form</field>
    <field name="model">tasks_sergio.move.tasks.wizard</field>
    <field name="arch" type="xml">
      <form>
        <group>
          <field name="sprint_id" readonly="1"/>
          <field name="project_id" invisible="1"/>
          <field name="next_sprint_id" required="1"
                 domain="[('project_id', '=', project_id), ('id', '!=', sprint_id)]"/>
        </group>
        <field name="task_ids">
          <list>
            <field name="code"/>
            <field name="name"/>
            <field name="developer_id"/>
            <field name="state" widget="badge"/>
          </list>
        </field>
        <footer>
          <button name="action_move_tasks" string="Mover tareas" type="object"
                  class="oe_highlight"/>
          <button string="Cancelar" special="cancel"/>
        </footer>
      </form>
    </field>
  </record>

  <record model="ir.actions.act_window" id="move_tasks_wizard_action">
    <field name="name">Mover tareas pendientes</field>
    <field name="res_model">tasks_sergio.move.tasks.wizard</field>
    <field name="view_mode">form</field>
    <field name="target">new</field>
  </record>
</odoo>
```

**La vista** es un formulario normal, con dos diferencias:

- No lleva `<sheet>`: en una ventana emergente no hace falta la «hoja»
- Los botones van en un **`<footer>`**, al pie de la ventana:
    - «Mover tareas»: `type="object"`, llama al método, como los del apartado anterior
    - «Cancelar»: `special="cancel"` cierra la ventana **sin hacer nada**. No necesita método

Otros detalles:

- `readonly="1"` en `sprint_id`: el sprint viene del registro de origen y no se debe cambiar
- `project_id` está oculto (`invisible="1"`), pero tiene que estar en la vista para poder usarlo en el `domain` de `next_sprint_id`
- `domain` en `next_sprint_id`: solo sprints del mismo proyecto y distintos del actual
- La lista de tareas pendientes la escribimos **dentro** del campo, con las columnas que nos interesan

**La acción** es un `ir.actions.act_window` como los de siempre, con una novedad:

- `target="new"`: abre la vista en una **ventana emergente**, en lugar de en la pantalla principal
- `view_mode="form"`: un asistente solo tiene formulario

### Seguridad

Aunque sea temporal, el asistente es un modelo y necesita su línea en `security/ir.access.csv`, como cualquier otro:

```
access_move_tasks_wizard_user,tasks_sergio.move.tasks.wizard user,tasks_sergio.move.tasks.wizard,base.group_user,crud,
```

Si falta, al pulsar el botón aparece un error de permisos.

## El Botón que Abre el Asistente

En el formulario del sprint (`views/sprint_views.xml`) añadimos una cabecera con un botón:

```xml
      <form>
        <header>
          <button name="%(move_tasks_wizard_action)d" string="Mover tareas pendientes"
                  type="action" class="oe_highlight"
                  invisible="status == 'planned'"/>
        </header>
        <sheet>
          ...
```

- `type="action"`: en lugar de llamar a un método, el botón **abre una acción**
- `name="%(move_tasks_wizard_action)d"`: el id de esa acción. La sintaxis `%(...)d` convierte el **id XML** (`move_tasks_wizard_action`) en el número que tiene en la base de datos
- `invisible="status == 'planned'"`: en un sprint que aún no ha empezado no tiene sentido mover sus tareas

| Botón | `name` | Qué hace |
|---|---|---|
| `type="object"` | Nombre de un método Python | Ejecuta el método |
| `type="action"` | `%(id_xml_de_la_accion)d` | Abre la acción (por ejemplo, un asistente) |

### El Orden en el Manifest

El botón del sprint usa `%(move_tasks_wizard_action)d`, así que la acción tiene que existir **antes** de cargar la vista del sprint. En el manifest, el XML del asistente va **antes** que `views/sprint_views.xml`:

```python
    'data': [
        'security/ir.access.csv',
        'data/res_partner_category_data.xml',
        'views/project_views.xml',
        'views/task_views.xml',
        'wizards/move_tasks_wizard_views.xml',
        'views/sprint_views.xml',
        ...
```

!!! danger "Si el orden está mal"
    En una base de datos donde el módulo ya estaba instalado puede que no notes nada, porque la acción ya existe de antes. Pero al instalarlo en una base de datos **nueva** falla con un error del tipo `External ID not found in the system: tasks_sergio.move_tasks_wizard_action`. Es el mismo problema de orden que vimos con los menús.

Actualiza el módulo (modelo nuevo, vistas nuevas y seguridad) y pruébalo en un sprint en curso con tareas sin terminar.

<figure markdown="span" align="center">
  ![Sprint con el botón del asistente](./imgs/ejemploT/43_SprintBotonAsistente.png){ width="80%" }
  <figcaption>El botón «Mover tareas pendientes» en la cabecera del sprint</figcaption>
</figure>

<figure markdown="span" align="center">
  ![Asistente para mover tareas](./imgs/ejemploT/44_AsistenteMoverTareas.png){ width="80%" }
  <figcaption>El asistente propone el siguiente sprint y muestra las tareas que va a mover</figcaption>
</figure>

<figure markdown="span" align="center">
  ![Sprint tras mover las tareas](./imgs/ejemploT/45_SprintTrasMover.png){ width="80%" }
  <figcaption>Tras pulsar «Mover tareas», en el sprint solo queda la tarea hecha</figcaption>
</figure>

??? note "Código completo de la sesión"
    **`__init__.py`**
    ```python
    from . import models
    from . import wizards
    ```

    **`wizards/__init__.py`**
    ```python
    from . import move_tasks_wizard
    ```

    **`wizards/move_tasks_wizard.py`**
    ```python
    from odoo import api, fields, models
    from odoo.exceptions import UserError


    class MoveTasksWizard(models.TransientModel):
        _name = 'tasks_sergio.move.tasks.wizard'
        _description = 'Asistente para mover las tareas pendientes de un sprint'

        sprint_id = fields.Many2one(
            'tasks_sergio.sprint',
            string="Sprint actual",
            required=True,
            default=lambda self: self.env.context.get('active_id'))

        project_id = fields.Many2one(
            'tasks_sergio.project',
            string="Proyecto",
            related='sprint_id.project_id')

        next_sprint_id = fields.Many2one(
            'tasks_sergio.sprint',
            string="Mover al sprint",
            compute="_compute_next_sprint_id",
            store=True,
            readonly=False,
            help="Se propone el siguiente sprint del proyecto; se puede cambiar")

        task_ids = fields.Many2many(
            'tasks_sergio.task',
            string="Tareas pendientes",
            compute="_compute_task_ids")

        @api.depends('sprint_id')
        def _compute_next_sprint_id(self):
            for wizard in self:
                wizard.next_sprint_id = self.env['tasks_sergio.sprint'].search(
                    [('project_id', '=', wizard.sprint_id.project_id.id),
                     ('start_date', '>', wizard.sprint_id.start_date)],
                    order='start_date', limit=1)

        @api.depends('sprint_id')
        def _compute_task_ids(self):
            for wizard in self:
                wizard.task_ids = wizard.sprint_id.task_ids.filtered(
                    lambda task: task.state not in ('done', 'cancelled'))

        def action_move_tasks(self):
            self.ensure_one()
            if not self.next_sprint_id:
                raise UserError("Elige el sprint al que mover las tareas.")
            if not self.task_ids:
                raise UserError("Este sprint no tiene tareas pendientes.")
            if self.next_sprint_id == self.sprint_id:
                raise UserError("Elige un sprint distinto del actual.")
            self.task_ids.write({'sprint_id': self.next_sprint_id.id})
    ```

    **`wizards/move_tasks_wizard_views.xml`**
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <odoo>
      <record model="ir.ui.view" id="move_tasks_wizard_view_form">
        <field name="name">tasks_sergio.move.tasks.wizard.form</field>
        <field name="model">tasks_sergio.move.tasks.wizard</field>
        <field name="arch" type="xml">
          <form>
            <group>
              <field name="sprint_id" readonly="1"/>
              <field name="project_id" invisible="1"/>
              <field name="next_sprint_id" required="1"
                     domain="[('project_id', '=', project_id), ('id', '!=', sprint_id)]"/>
            </group>
            <field name="task_ids">
              <list>
                <field name="code"/>
                <field name="name"/>
                <field name="developer_id"/>
                <field name="state" widget="badge"/>
              </list>
            </field>
            <footer>
              <button name="action_move_tasks" string="Mover tareas" type="object"
                      class="oe_highlight"/>
              <button string="Cancelar" special="cancel"/>
            </footer>
          </form>
        </field>
      </record>

      <record model="ir.actions.act_window" id="move_tasks_wizard_action">
        <field name="name">Mover tareas pendientes</field>
        <field name="res_model">tasks_sergio.move.tasks.wizard</field>
        <field name="view_mode">form</field>
        <field name="target">new</field>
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
                      invisible="status == 'planned'"/>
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

    **`security/ir.access.csv`**
    ```
    id,name,model_id,group_id/id,operation,domain
    access_task_user,tasks_sergio.task user,tasks_sergio.task,base.group_user,crud,
    access_sprint_user,tasks_sergio.sprint user,tasks_sergio.sprint,base.group_user,crud,
    access_technology_user,tasks_sergio.technology user,tasks_sergio.technology,base.group_user,crud,
    access_project_user,tasks_sergio.project user,tasks_sergio.project,base.group_user,crud,
    access_move_tasks_wizard_user,tasks_sergio.move.tasks.wizard user,tasks_sergio.move.tasks.wizard,base.group_user,crud,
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

Vas a crear un asistente **«Aplicar descuento»** para las comandas: el camarero elige un porcentaje y un motivo, y el total de la comanda se recalcula.

### Pasos a Realizar

1. **Campos nuevos en la comanda** (`models/order.py`)

    | Campo | Tipo | Detalles |
    |---|---|---|
    | `subtotal` | Float computado (`store=True`) | Importe: suma del precio final de los platos (lo que antes era el total) |
    | `discount` | Float | Descuento (%). Solo lectura: se cambia **solo** desde el asistente |
    | `discount_reason` | Selection | Motivo del descuento: Cliente habitual, Retraso en el servicio, Error de cocina. Solo lectura |
    | `total` | Float computado (`store=True`) | Importe menos el descuento |

    Pista: un mismo método puede calcular **dos** campos. Pon `compute="_compute_total"` en `subtotal` y en `total`, y en el método asigna los dos:

    ```python
        @api.depends('dish_ids.final_price', 'discount')
        def _compute_total(self):
            for order in self:
                order.subtotal = sum(order.dish_ids.mapped('final_price'))
                order.total = order.subtotal * (1 - order.discount / 100)
    ```

2. **El asistente** (`wizards/discount_wizard.py`, modelo `kitchen_tunombre.discount.wizard`)

    | Campo | Tipo | Detalles |
    |---|---|---|
    | `order_id` | Many2one a comanda | Obligatorio. Por defecto, la comanda desde la que se abre (`active_id`) |
    | `subtotal` | Float relacionado | El importe de la comanda (`related='order_id.subtotal'`), para verlo en la ventana |
    | `discount` | Float | Obligatorio, por defecto 10 |
    | `reason` | Selection | Los mismos motivos que en la comanda. Obligatorio |

    Método `action_apply`, con `UserError` si:

    - La comanda está **pagada o cancelada**
    - El descuento **no** es mayor que 0 o supera el **50 %**

    Si todo es correcto, escribe en la comanda el descuento y el motivo.

3. **Vista y acción del asistente** (`wizards/discount_wizard_views.xml`)

    Formulario con la comanda (solo lectura), el importe, el descuento y el motivo; en el pie, «Aplicar descuento» y «Cancelar». Acción con `target="new"`.

4. **Botón en la comanda**

    En la cabecera del formulario de comanda, un botón «Aplicar descuento» de tipo `action`, visible solo en las comandas **confirmadas o servidas**.

    En el formulario, muestra el importe, el descuento y su motivo (estos dos, solo si hay descuento: `invisible="not discount"`) y el total.

5. **Registrar todo**

    - `wizards/__init__.py` y `from . import wizards` en el `__init__.py` principal
    - La línea del asistente en `security/ir.access.csv`
    - `wizards/discount_wizard_views.xml` en el manifest, **antes** de `views/order_views.xml`

6. **Actualizar y comprobar.**

### Verificaciones y Resultado Esperado

| Prueba | Resultado esperado |
|---|---|
| Comanda en borrador | No aparece el botón «Aplicar descuento» |
| Comanda servida → Aplicar descuento | Se abre la ventana con la comanda y su importe ya puestos y un 10 % de descuento |
| Cancelar en la ventana | Se cierra sin cambiar nada |
| Descuento del 80 % | Mensaje de error; la ventana sigue abierta para corregirlo |
| Aplicar un 10 % por «Retraso en el servicio» a una comanda de 29 € | La ventana se cierra; la comanda muestra descuento 10 %, el motivo y total 26,10 € |
| Intentar escribir el descuento directamente en la comanda | No se puede: es de solo lectura |
| Instalar el módulo en una base de datos nueva | Se instala sin errores (comprueba el orden del manifest) |

<figure markdown="span" align="center">
  ![Asistente de descuento](./imgs/ejemploT/46_AsistenteDescuento.png){ width="80%" }
  <figcaption>El asistente «Aplicar descuento» abierto desde una comanda servida</figcaption>
</figure>

<figure markdown="span" align="center">
  ![Comanda con descuento](./imgs/ejemploT/47_ComandaConDescuento.png){ width="80%" }
  <figcaption>La comanda con el descuento aplicado y el total recalculado</figcaption>
</figure>

!!!question "Preguntas para Reflexionar"

    1. ¿Por qué el asistente hereda de `TransientModel` y no de `Model`? ¿Qué pasaría con la base de datos si fuera un `Model`?
    2. ¿Cómo sabe el asistente desde qué comanda lo has abierto?
    3. ¿Qué diferencia hay entre un botón `type="object"` y uno `type="action"`?
    4. El descuento de la comanda es de solo lectura, pero el asistente lo cambia. ¿Por qué funciona? ¿Qué ventaja tiene obligar a pasar por el asistente?

## Enlaces de interés

- [Documentación oficial: Acciones de ventana y `target` (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/actions.html)
- [Documentación oficial: Botones de formulario (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html#reference-view-architectures-form-button)
- [Documentación oficial: Modelos (`Model`, `TransientModel`) (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#reference-orm-models)
- [Documentación oficial: Server framework 101 - Ready For Some Action? (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/09_actions.html)
