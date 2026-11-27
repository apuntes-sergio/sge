---
title: Herencia de modelos y vistas
description: Ampliar modelos y vistas de Odoo (res.partner) con _inherit, vistas heredadas, xpath, domain y context en Odoo 20
---

# Herencia de Modelos y Vistas

La **herencia** es uno de los mecanismos más potentes de Odoo: permite **ampliar** modelos y vistas que ya existen (de Odoo o de otros módulos) **sin tocar su código**. Así funcionan casi todos los módulos de Odoo: el módulo de Ventas, por ejemplo, añade campos al modelo de contactos que define el módulo base.

En este apartado aprovecharemos el modelo de **contactos** de Odoo para gestionar los **desarrolladores** de nuestros proyectos.

!!! note "Consulta rápida"
    Tienes un resumen de herencia de modelos y vistas en las chuletas [R1. Campos y modelos](r1_campos_modelos.md) y [R2. Vistas y widgets](r2_vistas_widgets.md).

## Tipos de Herencia en Odoo

Odoo ofrece tres formas de herencia de modelos:

| Tipo | Código | Qué hace | ¿Nueva tabla? |
|---|---|---|---|
| **De clase (extensión)** | Solo `_inherit = 'res.partner'` | **Amplía** el modelo existente: añade campos y métodos, o modifica los que ya tiene | No: los campos nuevos se añaden a la tabla original |
| **Por prototipo** | `_name = 'nuevo.modelo'` + `_inherit = 'res.partner'` | Crea un modelo **nuevo** que copia la estructura del original | Sí |
| **Por delegación** | `_inherits = {'res.partner': 'partner_id'}` | El modelo nuevo **contiene** un registro del original y usa sus campos como si fueran propios | Sí (y cada registro tiene su contacto asociado) |

<figure markdown="span" align="center">
  ![Tipos de herencia](./imgs/ejemploT/22_TiposHerenciaOdoo.png){ width="60%" }
  <figcaption>Tipos de herencia en Odoo (fuente: documentación oficial de Odoo)</figcaption>
</figure>

La **herencia de clase** es, con diferencia, **la más utilizada**, y es la que vamos a trabajar.

## El Problema: ¿Dónde Guardamos a los Desarrolladores?

Nuestro módulo tiene proyectos, sprints, tareas y tecnologías, pero **no tiene personas**: nadie hace las tareas.

Podríamos crear un modelo `tasks_sergio.developer` con nombre, correo, teléfono... pero Odoo ya tiene un modelo para eso: **`res.partner`** (Contactos), que guarda clientes, proveedores, empleados... Un desarrollador es, en esencia, **un contacto más** con algunos datos propios.

La solución: **ampliar `res.partner`** con lo que nos falta.

## Paso 1: Heredar el Modelo

### Crear `models/res_partner.py`

Por convención, el fichero de un modelo heredado se llama como el modelo (`res.partner` → `res_partner.py`):

```python
from odoo import fields, models


class ResPartner(models.Model):
    _inherit = 'res.partner'

    is_developer = fields.Boolean(
        string="Es desarrollador",
        help="Marca los contactos que son desarrolladores")

    technology_ids = fields.Many2many(
        'tasks_sergio.technology',
        relation='tasks_sergio_partner_technology_rel',
        column1='partner_id',
        column2='technology_id',
        string="Tecnologías",
        help="Tecnologías que domina el desarrollador")
```

**Puntos clave:**

- **`_inherit = 'res.partner'`**: indica el modelo que ampliamos. **No ponemos `_name`**: al no indicar un nombre nuevo, Odoo entiende que ampliamos el modelo existente (en apuntes antiguos verás `_name = 'res.partner'` junto a `_inherit`; funciona igual, pero sobra)
- **No se crea ninguna tabla**: los campos `is_developer` y `technology_ids` se añaden a la tabla `res_partner` que ya existe
- **No hay que añadir permisos** en `ir.access.csv`: el modelo ya es de Odoo y ya los tiene

Impórtalo en `models/__init__.py`:

```python
from . import project
from . import task
from . import sprint
from . import technology
from . import res_partner
```

### El Many2many en los Dos Lados

Queremos ver las tecnologías de cada desarrollador **y** los desarrolladores de cada tecnología. En `models/technology.py` añadimos el campo inverso:

```python
    developer_ids = fields.Many2many(
        'res.partner',
        relation='tasks_sergio_partner_technology_rel',
        column1='technology_id',
        column2='partner_id',
        string="Desarrolladores",
        help="Desarrolladores que dominan esta tecnología")
```

Esta es la **forma explícita** de Many2many que vimos como ampliación en el apartado *Campos Básicos y Relacionales*. Aquí sí la necesitamos: para que los dos campos compartan los mismos datos, tienen que usar **la misma tabla intermedia** (`relation`), con las columnas **cruzadas**:

| Campo | `relation` | `column1` (yo) | `column2` (el otro) |
|---|---|---|---|
| `res.partner.technology_ids` | `tasks_sergio_partner_technology_rel` | `partner_id` | `technology_id` |
| `tasks_sergio.technology.developer_ids` | `tasks_sergio_partner_technology_rel` | `technology_id` | `partner_id` |

!!! note "¿Y la forma corta?"
    La forma corta (`fields.Many2many('res.partner')` en un lado y `fields.Many2many('tasks_sergio.technology')` en el otro) también funcionaría: Odoo genera el nombre de la tabla a partir de los dos modelos y llega al mismo nombre desde ambos lados, como pasó con tareas y tecnologías.

    Pero cuando ampliamos un modelo de **otro módulo** se recomienda la forma explícita: deja claro el nombre de la tabla y evita choques. Si otro módulo creara también una relación corta entre contactos y tecnologías, con otro significado, **las dos compartirían la misma tabla** y mezclarían sus datos.

Añade `developer_ids` al formulario de Tecnología (con `widget="many2many_tags"`) y actualiza el módulo: **Aplicaciones → ⋮ → Actualizar**.

### Verificación

En modo desarrollador, ve a **Ajustes → Técnico → Estructura de la base de datos → Campos** y busca `developer`. Verás que `is_developer` pertenece al modelo **Contacto** (`res.partner`). No existe ningún modelo «desarrollador»: es el mismo modelo de contactos, ampliado.

También aparece en el modelo **Usuario** (`res.users`): los usuarios de Odoo heredan de los contactos **por delegación** (cada usuario tiene su contacto), así que ven sus campos, incluidos los nuevos.

<figure markdown="span" align="center">
  ![Herencia de modelo](./imgs/ejemploT/23_EjemploHerenciaModeo.png){ width="85%" }
  <figcaption>Campo nuevo añadido por herencia al modelo res.partner</figcaption>
</figure>

Esta es la potencia de la herencia: muchos módulos pueden ampliar el mismo modelo sin interferir entre sí. Si instalas Ventas, Contabilidad o Empleados, cada uno añade sus propios campos a `res.partner`.

## Paso 2: Un Menú para los Desarrolladores

Para acceder a los desarrolladores desde nuestro módulo, creamos una acción sobre `res.partner` y un menú. Crea `views/res_partner_views.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
  <!-- ==================== DESARROLLADORES (herencia de contactos) ==================== -->
  <record model="ir.actions.act_window" id="developer_action">
    <field name="name">Desarrolladores</field>
    <field name="res_model">res.partner</field>
    <field name="view_mode">list,form</field>
  </record>
</odoo>
```

En `views/menus.xml`:

```xml
  <menuitem name="Desarrolladores" id="menu_developers" parent="menu_management"
            action="developer_action" sequence="40"/>
```

Y en el manifest, `views/res_partner_views.xml` **antes** de `views/menus.xml`.

Actualiza el módulo y entra en **Desarrolladores**. Funciona, pero tiene dos problemas:

- Aparecen **todos los contactos** (tu empresa, tu usuario...), no solo los desarrolladores
- El formulario es el de contactos de siempre: **no aparecen nuestros campos**

Vamos a resolver los dos, empezando por el formulario.

## Paso 3: Heredar la Vista de Formulario

Igual que con el modelo, **nunca modificamos la vista original** de Odoo: creamos una vista **heredada** que indica solo los cambios.

### Averiguar el Nombre de la Vista

Para heredar una vista necesitamos su **ID externo**. Con el **modo desarrollador** activado, abre un contacto desde el menú Desarrolladores, pulsa el icono del **bicho** 🐞 de la barra superior y elige **Vista: Form**.

<figure markdown="span" align="center">
  ![Acceso a información de vista](./imgs/ejemploT/24_EjemploHerenciaAccesoVistaForm.png){ width="60%" }
  <figcaption>Menú de depuración: acceso a la vista del formulario</figcaption>
</figure>

Se abre la ficha de la vista. Nos interesan dos cosas:

1. El **ID externo**: `base.view_partner_form` (módulo `base`, vista `view_partner_form`)
2. La pestaña **Arquitectura**: el XML completo de la vista. Aquí buscaremos los nombres (`name`) de los elementos que queremos modificar, por ejemplo `<page name='internal_notes'>` (la pestaña Notas)

<figure markdown="span" align="center">
  ![ID externo de la vista](./imgs/ejemploT/25_EjemploHerenciaNombreVistaHeredada.png){ width="60%" }
  <figcaption>ID externo de la vista a heredar: base.view_partner_form</figcaption>
</figure>

!!! warning "Mira, pero no toques"
    Desde esta ficha se puede editar la vista, y Odoo te avisa de que no lo hagas: los cambios se pierden al actualizar. **Solo la consultamos.** Los cambios se hacen siempre con vistas heredadas en nuestro módulo.

De la misma forma, desde el listado (**Vista: List**) averiguarías que la lista de contactos es `base.view_partner_tree`.

### La Vista Heredada

En `views/res_partner_views.xml`, **antes** de la acción:

```xml
  <!-- Formulario: copia del formulario de contactos con nuestros cambios -->
  <record model="ir.ui.view" id="partner_view_form_developer">
    <field name="name">res.partner.form.developer</field>
    <field name="model">res.partner</field>
    <field name="inherit_id" ref="base.view_partner_form"/>
    <field name="mode">primary</field>
    <field name="arch" type="xml">
      <!-- Ocultar lo que no necesitamos -->
      <field name="website" position="attributes">
        <attribute name="invisible">1</attribute>
      </field>
      <xpath expr="//page[@name='sales_purchases']" position="attributes">
        <attribute name="invisible">1</attribute>
      </xpath>
      <!-- Nueva pestaña después de Notas -->
      <xpath expr="//page[@name='internal_notes']" position="after">
        <page name="developer" string="Datos del desarrollador">
          <group>
            <field name="is_developer"/>
            <field name="technology_ids" widget="many2many_tags"/>
          </group>
        </page>
      </xpath>
    </field>
  </record>
```

!!! note "Explicación del código"

    **1. Los campos nuevos de la vista**

    | Campo | Para qué |
    |---|---|
    | `inherit_id` | La vista de la que heredamos (el ID externo que hemos averiguado) |
    | `mode` = `primary` | Crea una vista **nueva** (una copia con nuestros cambios) y deja el formulario de contactos **como estaba**. Sin `mode` (o con `extension`, el valor por defecto) los cambios se aplicarían al formulario original y los verían **todos** los contactos de Odoo |
    | `arch` | Ya no es el formulario completo: es una **lista de cambios** |

    **2. Cada cambio tiene dos partes**: **dónde** (el localizador) y **qué** hacer (`position`).

    Hay dos formas de localizar un elemento:

    - **Por nombre de campo**: `<field name="website" position="...">` localiza el primer campo `website` del formulario. Es la forma más sencilla cuando el elemento es un campo
    - **Con `xpath`**: `<xpath expr="//page[@name='internal_notes']" position="...">` localiza cualquier elemento. `//page[@name='internal_notes']` se lee: «en cualquier parte (`//`), un `page` cuyo atributo `name` sea `internal_notes`»

    **3. Los valores de `position`**

    | `position` | Qué hace |
    |---|---|
    | `after` | Añade el contenido **después** del elemento localizado |
    | `before` | Lo añade **antes** |
    | `inside` | Lo añade **dentro**, al final (es el valor por defecto) |
    | `replace` | **Sustituye** el elemento por el contenido (si el contenido está vacío, lo elimina) |
    | `attributes` | **Cambia atributos** del elemento con `<attribute name="...">` |

!!! tip "Oculta, no borres"
    Para quitar algo de la vista, mejor `position="attributes"` con `invisible` que `position="replace"` vacío. Si otro módulo hereda también el formulario y busca el campo que has borrado, su vista dará error; si solo está oculto, sigue ahí.

!!! warning "Error típico: el localizador no encuentra nada"
    Si escribes mal el nombre (`internal_note` en vez de `internal_notes`), al actualizar el módulo falla con un error como este (en inglés: *cannot be located in parent view*):
    ```text
    El elemento '<xpath expr="//page[@name='internal_note']">' no puede ser localizado en la vista padre
    ```
    Vuelve a la Arquitectura de la vista y copia el nombre exacto.

### Decirle a la Acción qué Vistas Usar

Si actualizas ahora, el formulario de Desarrolladores **sigue siendo el de siempre**. El modelo `res.partner` tiene ahora **dos** formularios (el original y el nuestro), y la acción usa el original, que tiene más prioridad.

Hay que indicarle a la acción qué vista usar para cada modo. En `views/res_partner_views.xml`, **después** de la acción:

```xml
  <!-- Qué vista de lista usa la acción -->
  <record model="ir.actions.act_window.view" id="developer_action_view_list">
    <field name="sequence" eval="1"/>
    <field name="view_mode">list</field>
    <field name="view_id" ref="base.view_partner_tree"/>
    <field name="act_window_id" ref="developer_action"/>
  </record>

  <!-- Qué vista de formulario usa la acción -->
  <record model="ir.actions.act_window.view" id="developer_action_view_form">
    <field name="sequence" eval="2"/>
    <field name="view_mode">form</field>
    <field name="view_id" ref="partner_view_form_developer"/>
    <field name="act_window_id" ref="developer_action"/>
  </record>
```

| Campo | Para qué |
|---|---|
| `sequence` | Orden: la lista (1) se muestra antes que el formulario (2) |
| `view_mode` | El tipo de vista que estamos fijando |
| `view_id` | La vista concreta: la lista de contactos de Odoo y **nuestro** formulario |
| `act_window_id` | La acción a la que se aplica |

!!! tip "El orden dentro del fichero importa"
    Estos registros hacen referencia a la acción (`developer_action`) y a la vista (`partner_view_form_developer`), así que deben ir **después** de ellas en el XML, igual que `menus.xml` va el último en el manifest.

Actualiza el módulo, entra en Desarrolladores y abre un contacto: verás la pestaña **Datos del desarrollador** y ya no aparecen el sitio web ni la pestaña Ventas y compras. Si abres el mismo contacto desde otro sitio de Odoo, verás el formulario original, sin cambios.

## Paso 4: Solo Desarrolladores

### Filtrar la Acción con `domain` y `context`

Seguimos viendo todos los contactos. Añadimos dos campos a la acción:

```xml
  <!-- Acción: solo desarrolladores -->
  <record model="ir.actions.act_window" id="developer_action">
    <field name="name">Desarrolladores</field>
    <field name="res_model">res.partner</field>
    <field name="view_mode">list,form</field>
    <field name="domain">[('is_developer', '=', True)]</field>
    <field name="context">{'default_is_developer': True}</field>
  </record>
```

- **`domain`**: filtra los registros que muestra la acción. Es la misma sintaxis de dominio que usamos en `search()`: aquí, solo los contactos con `is_developer` marcado
- **`context`**: el prefijo **`default_`** seguido del nombre de un campo le da un **valor por defecto** al crear desde esta acción. Así, todo contacto creado desde Desarrolladores nace con `is_developer` marcado

!!! tip "`default_` es otra forma de dar valores por defecto"
    En el apartado *Validaciones y Valores por Defecto* pusimos los valores por defecto en el **campo** (para todo el modelo). Con `default_` en el contexto, el valor por defecto se aplica **solo desde esta acción**: los contactos que se creen desde otro sitio de Odoo no serán desarrolladores.

Recuerda: los contactos que ya existían **no** tienen `is_developer` marcado, así que la lista aparecerá vacía hasta que crees desarrolladores nuevos.

### Pestaña Visible Solo para Desarrolladores

Si un contacto no es desarrollador, la pestaña no tiene sentido. Y el campo `is_developer` no debería tocarse a mano: si alguien lo desmarca, el contacto desaparece de la lista. Modificamos la pestaña:

```xml
      <xpath expr="//page[@name='internal_notes']" position="after">
        <page name="developer" string="Datos del desarrollador" invisible="not is_developer">
          <group>
            <field name="is_developer" invisible="1"/>
            <field name="technology_ids" widget="many2many_tags"/>
          </group>
        </page>
      </xpath>
```

- **`invisible="not is_developer"`** en la pestaña: se oculta cuando el contacto no es desarrollador. Es una expresión Python que se evalúa con los valores del formulario
- **`invisible="1"`** en `is_developer`: el campo sigue en la vista (la expresión de la pestaña lo necesita), pero el usuario no lo ve ni lo puede cambiar

## Paso 5: Asignar Desarrolladores a las Tareas

Cada tarea la realiza un desarrollador, y un desarrollador puede tener muchas tareas.

### El Campo en la Tarea

En `models/task.py`:

```python
    developer_id = fields.Many2one(
        'res.partner',
        string="Desarrollador",
        help="Desarrollador que realiza la tarea")
```

Como los desarrolladores son contactos, la relación es con `res.partner`.

Y su inverso en `models/res_partner.py`, para ver las tareas desde el desarrollador:

```python
    task_ids = fields.One2many(
        'tasks_sergio.task',
        'developer_id',
        string="Tareas asignadas")
```

Añade `task_ids` a la pestaña del desarrollador, debajo del `<group>`:

```xml
          <field name="task_ids"/>
```

!!! note "¿Responsable o desarrollador?"
    La tarea ya tenía un **Responsable** (`user_id`, del apartado *Validaciones y Valores por Defecto*). Son cosas distintas:

    - **Responsable** (`res.users`): un **usuario** de Odoo que gestiona la tarea. Tiene que poder entrar en Odoo
    - **Desarrollador** (`res.partner`): la **persona** que hace el trabajo. Es un contacto: puede ser alguien externo sin usuario en Odoo

### El Campo en la Vista de la Tarea

En el formulario de la tarea, después de `user_id`:

```xml
            <field name="developer_id"
                   domain="[('is_developer', '=', True)]"
                   context="{'form_view_ref': 'tasks_sergio.partner_view_form_developer',
                             'default_is_developer': True}"/>
```

- **`domain`**: en el desplegable aparecen **solo desarrolladores**, no todos los contactos
- **`context`**:
    - **`form_view_ref`**: si desde la tarea abres o creas un desarrollador, se usa **nuestro** formulario. El nombre lleva delante el módulo (`tasks_sergio.`); si no, Odoo no lo encuentra y usa el formulario por defecto
    - **`default_is_developer`**: si creas un desarrollador desde el desplegable («Crear y editar...»), nace marcado como desarrollador

Actualiza el módulo (campos nuevos).

### Verificación

1. Crea dos desarrolladores desde el menú Desarrolladores, con alguna tecnología
2. En una tarea, abre el desplegable Desarrollador: solo aparecen ellos
3. Desde el desplegable, crea uno nuevo con «Crear y editar...»: se abre nuestro formulario, con la pestaña del desarrollador
4. Abre un desarrollador: en su pestaña aparecen sus tareas
5. Abre una tecnología: aparecen los desarrolladores que la dominan

## Paso 6: Etiqueta Automática con `@api.onchange`

Los contactos de Odoo tienen **Etiquetas** (`category_id`, modelo `res.partner.category`). Queremos que todo desarrollador tenga la etiqueta **Desarrollador** sin que nadie tenga que ponerla.

### La Etiqueta: un Fichero de Datos

La etiqueta tiene que existir antes de poder asignarla. En lugar de crearla a mano en cada base de datos, la creamos **desde el módulo** con un fichero de datos, `data/res_partner_category_data.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
  <!-- Etiqueta de contacto que se asigna a los desarrolladores -->
  <record id="partner_category_developer" model="res.partner.category">
    <field name="name">Desarrollador</field>
  </record>
</odoo>
```

Es la misma estructura que las vistas y las acciones: un `<record>` con un `id` y un modelo. La diferencia es que este crea **datos** (un registro de etiqueta) en lugar de una vista. Lo añadimos al manifest después de la seguridad:

```python
    'data': [
        'security/ir.access.csv',
        'data/res_partner_category_data.xml',
        'views/project_views.xml',
        ...
    ],
```

!!! note "Ficheros de datos"
    Los veremos con más detalle en el apartado de datos de demostración. Por ahora basta con saber que, al instalar o actualizar el módulo, Odoo crea (o actualiza) los registros que contienen.

### El Método `onchange`

En `models/res_partner.py` (añade `api` al `import`):

```python
from odoo import api, fields, models

...

    @api.onchange('is_developer')
    def _onchange_is_developer(self):
        category = self.env.ref('tasks_sergio.partner_category_developer')
        for partner in self:
            if partner.is_developer:
                partner.category_id = partner.category_id | category
```

!!! note "Explicación del código"

    - **`@api.onchange('is_developer')`**: el método se ejecuta **en el formulario**, cada vez que cambia `is_developer`, antes de guardar. Como el contexto de la acción lo marca al crear, se ejecuta nada más abrir un desarrollador nuevo
    - **`self.env.ref('tasks_sergio.partner_category_developer')`**: obtiene el registro a partir de su **ID externo** (módulo + `id` del XML). Es más seguro que buscar por nombre: si alguien renombra la etiqueta, la seguimos encontrando
    - **`partner.category_id | category`**: une las etiquetas que ya tenía con la nueva, sin repetir y **sin quitar** las demás. Es el operador `|` del apartado *Campos Computados Relacionales*
    - **`if partner.is_developer`**: solo añade la etiqueta al marcar; al desmarcar no hace nada

!!! tip "`onchange` o `compute`"
    `@api.onchange` solo actúa **en el formulario**: si se crea un desarrollador por código o importando datos, no se ejecuta. Es útil para ayudar al usuario mientras rellena un formulario. Para lógica que deba cumplirse siempre, usa campos computados o restricciones.

Actualiza el módulo (fichero de datos nuevo).

### Verificación

1. Crea un desarrollador nuevo: sin guardar, ya tiene la etiqueta **Desarrollador**
2. Añádele otra etiqueta y guarda: conserva las dos

<figure markdown="span" align="center">
  ![Nueva pestaña en contactos](./imgs/ejemploT/26_EjemploHerenciaNuevaPestanya.png){ width="75%" }
  <figcaption>Formulario de desarrollador: contacto ampliado con herencia</figcaption>
</figure>

## Resumen

| Queremos... | Usamos |
|---|---|
| Añadir campos o métodos a un modelo existente | `_inherit = 'modelo'` (sin `_name`) |
| Un Many2many visible desde los dos modelos | `relation`, `column1` y `column2` iguales y cruzados |
| Modificar un formulario sin afectar al original | Vista con `inherit_id` y `mode` = `primary` |
| Localizar un campo en la vista | `<field name="..." position="...">` |
| Localizar cualquier otro elemento | `<xpath expr="//page[@name='...']" position="...">` |
| Que una acción use nuestro formulario | `ir.actions.act_window.view` con `view_id` |
| Mostrar solo algunos registros | `domain` en la acción o en el campo |
| Valor por defecto solo desde una acción o campo | `context` con `default_campo` |
| Abrir nuestro formulario desde un campo relacional | `context` con `form_view_ref` |
| Reaccionar a cambios en el formulario | `@api.onchange` |
| Crear registros desde el módulo | Fichero de datos (`data/...xml`) |

??? note "Código completo de la sesión"
    **`models/res_partner.py`**
    ```python
    from odoo import api, fields, models


    class ResPartner(models.Model):
        _inherit = 'res.partner'

        is_developer = fields.Boolean(
            string="Es desarrollador",
            help="Marca los contactos que son desarrolladores")

        technology_ids = fields.Many2many(
            'tasks_sergio.technology',
            relation='tasks_sergio_partner_technology_rel',
            column1='partner_id',
            column2='technology_id',
            string="Tecnologías",
            help="Tecnologías que domina el desarrollador")

        task_ids = fields.One2many(
            'tasks_sergio.task',
            'developer_id',
            string="Tareas asignadas")

        @api.onchange('is_developer')
        def _onchange_is_developer(self):
            category = self.env.ref('tasks_sergio.partner_category_developer')
            for partner in self:
                if partner.is_developer:
                    partner.category_id = partner.category_id | category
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

        developer_ids = fields.Many2many(
            'res.partner',
            relation='tasks_sergio_partner_technology_rel',
            column1='technology_id',
            column2='partner_id',
            string="Desarrolladores",
            help="Desarrolladores que dominan esta tecnología")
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
    ```

    **`models/__init__.py`**
    ```python
    from . import project
    from . import task
    from . import sprint
    from . import technology
    from . import res_partner
    ```

    **`data/res_partner_category_data.xml`**
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <odoo>
      <!-- Etiqueta de contacto que se asigna a los desarrolladores -->
      <record id="partner_category_developer" model="res.partner.category">
        <field name="name">Desarrollador</field>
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
    }
    ```

    **`views/res_partner_views.xml`**
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <odoo>
      <!-- ==================== DESARROLLADORES (herencia de contactos) ==================== -->

      <!-- Formulario: copia del formulario de contactos con nuestros cambios -->
      <record model="ir.ui.view" id="partner_view_form_developer">
        <field name="name">res.partner.form.developer</field>
        <field name="model">res.partner</field>
        <field name="inherit_id" ref="base.view_partner_form"/>
        <field name="mode">primary</field>
        <field name="arch" type="xml">
          <!-- Ocultar lo que no necesitamos -->
          <field name="website" position="attributes">
            <attribute name="invisible">1</attribute>
          </field>
          <xpath expr="//page[@name='sales_purchases']" position="attributes">
            <attribute name="invisible">1</attribute>
          </xpath>
          <!-- Nueva pestaña después de Notas -->
          <xpath expr="//page[@name='internal_notes']" position="after">
            <page name="developer" string="Datos del desarrollador" invisible="not is_developer">
              <group>
                <field name="is_developer" invisible="1"/>
                <field name="technology_ids" widget="many2many_tags"/>
              </group>
              <field name="task_ids"/>
            </page>
          </xpath>
        </field>
      </record>

      <!-- Acción: solo desarrolladores -->
      <record model="ir.actions.act_window" id="developer_action">
        <field name="name">Desarrolladores</field>
        <field name="res_model">res.partner</field>
        <field name="view_mode">list,form</field>
        <field name="domain">[('is_developer', '=', True)]</field>
        <field name="context">{'default_is_developer': True}</field>
      </record>

      <!-- Qué vista de lista usa la acción -->
      <record model="ir.actions.act_window.view" id="developer_action_view_list">
        <field name="sequence" eval="1"/>
        <field name="view_mode">list</field>
        <field name="view_id" ref="base.view_partner_tree"/>
        <field name="act_window_id" ref="developer_action"/>
      </record>

      <!-- Qué vista de formulario usa la acción -->
      <record model="ir.actions.act_window.view" id="developer_action_view_form">
        <field name="sequence" eval="2"/>
        <field name="view_mode">form</field>
        <field name="view_id" ref="partner_view_form_developer"/>
        <field name="act_window_id" ref="developer_action"/>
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
                <field name="developer_id"
                       domain="[('is_developer', '=', True)]"
                       context="{'form_view_ref': 'tasks_sergio.partner_view_form_developer',
                                 'default_is_developer': True}"/>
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
      <menuitem name="Desarrolladores" id="menu_developers" parent="menu_management"
                action="developer_action" sequence="40"/>
    </odoo>
    ```

---

## 🧩 Tu Turno: Gestor de Cocina

Vas a ampliar el modelo de contactos de Odoo para gestionar los **camareros** del restaurante: contactos con un turno, una sección asignada y los menús que recomiendan.

### Pasos a Realizar

1. **Heredar `res.partner`** en `models/res_partner.py`

    Campos a añadir:

    - `is_waiter`: Boolean («Es camarero»)
    - `shift`: Selection («Turno») con las opciones mañana, tarde y noche (claves en inglés: `morning`, `afternoon`, `night`)
    - `section`: Char («Sección»), la zona asignada: terraza, sala, barra...
    - `menu_ids`: Many2many con tus menús («Menús que recomienda»)

    Recuerda: solo `_inherit`, sin `_name`, y sin permisos nuevos. Impórtalo en `models/__init__.py`.

2. **Averiguar los nombres en la vista de contactos**

    Con el modo desarrollador, consulta la Arquitectura de `base.view_partner_form` y localiza:

    - El `name` de la pestaña **Contactos**
    - El `name` del `div` que contiene el **NIF**
    - El campo **Puesto de trabajo**

3. **Crear la vista heredada** (`mode` = `primary`) en `views/res_partner_views.xml`

    - **Oculta** la pestaña Contactos y el bloque del NIF
    - Añade el campo `section` **justo después** de Puesto de trabajo
    - Añade una pestaña **Camarero** después de Notas con `is_waiter` (invisible), `shift` y `menu_ids` (con `widget="many2many_tags"`)
    - La pestaña solo debe verse si el contacto es camarero

4. **Acción y menú**

    - Acción **Camareros** sobre `res.partner` con `domain` (solo camareros) y `context` (`default_is_waiter`)
    - Los dos `ir.actions.act_window.view`: lista de contactos de Odoo y **tu** formulario
    - Un menú **Personal** dentro de Cocina, con la opción **Camareros**
    - Añade la vista al manifest, antes de `views/menus.xml`

5. **Etiqueta automática**

    - Crea `data/res_partner_category_data.xml` con la etiqueta **Camarero** y añádelo al manifest
    - Con `@api.onchange('is_waiter')`, añade la etiqueta al marcar el campo, sin quitar las que ya tenga

6. **Actualizar el módulo**

### Datos de Prueba

| Nombre | Turno | Sección |
|---|---|---|
| Juan López | Mañana | Terraza |
| María García | Tarde | Sala principal |
| Pedro Martínez | Noche | Barra |

### Verificaciones y Resultado Esperado

| Prueba | Resultado esperado |
|---|---|
| Entrar en Personal → Camareros | Solo aparecen camareros (al principio, ninguno) |
| Crear un camarero | Sin guardar, ya tiene la etiqueta **Camarero** y se ve la pestaña Camarero |
| Mirar el formulario del camarero | No aparecen la pestaña Contactos ni el NIF; Sección está debajo de Puesto de trabajo |
| Asignarle turno, sección y dos menús, y guardar | Se guardan; en la lista solo aparecen camareros |
| Abrir tu empresa (u otro contacto) desde otro sitio de Odoo | Formulario original: con NIF y pestaña Contactos, sin Sección ni pestaña Camarero |

!!!question "Preguntas para Reflexionar"

    1. ¿En qué tabla de la base de datos se guarda el turno de un camarero? ¿Hay una tabla «camarero»?
    2. ¿Qué pasaría si quitaras `<field name="mode">primary</field>` de tu vista?
    3. ¿Por qué `is_waiter` tiene que estar en la vista aunque sea invisible?
    4. Si importas camareros desde un CSV con `is_waiter` marcado, ¿tendrán la etiqueta Camarero? ¿Por qué?

## Enlaces de interés

- [Documentación oficial: Herencia y extensión de modelos (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#reference-orm-inheritance)
- [Documentación oficial: Herencia de vistas, localizadores y `position` (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_records.html#reference-view-records-inheritance)
- [Documentación oficial: Server framework 101 - Inheritance (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/12_inheritance.html)
- [W3Schools: Sintaxis de XPath](https://www.w3schools.com/xml/xpath_syntax.asp)
