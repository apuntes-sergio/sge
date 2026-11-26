---
title: "R2. Vistas y widgets"
description: Chuleta de consulta rápida de vistas, botones y widgets en Odoo 20
---

# R2. Vistas y widgets

Página de **consulta rápida**. Todas las vistas de esta página están probadas en Odoo 20 sobre el mismo modelo de ejemplo (`ref_demo.product`, ver [R1](r1_campos_modelos.md)).

!!! note "Documentación oficial"
    Referencia completa: [View architectures de Odoo 20](https://www.odoo.com/documentation/20.0/developer/reference/user_interface/view_architectures.html).

## Estructura común

Todas las vistas son registros del modelo `ir.ui.view`:

```xml
<record id="product_view_list" model="ir.ui.view">
    <field name="name">ref_demo.product.list</field>
    <field name="model">ref_demo.product</field>
    <field name="arch" type="xml">
        <list>
            <field name="name"/>
        </list>
    </field>
</record>
```

| Elemento | Qué es |
|----------|--------|
| `id` | Identificador XML. Convención: `modelo_view_tipo` (`product_view_form`) |
| `name` | Nombre descriptivo (`modelo.tipo`) |
| `model` | Modelo al que pertenece |
| `priority` | Si hay varias vistas del mismo tipo, se usa la de **número más bajo** (por defecto 16) |

Si no defines una vista, Odoo genera una muy básica automáticamente.

## Tipos de vista

| Etiqueta | Vista | Mínimo imprescindible |
|----------|-------|-----------------------|
| `<list>` | Lista | Campos |
| `<form>` | Formulario | Campos |
| `<search>` | Barra de búsqueda | Campos y filtros |
| `<kanban>` | Tarjetas | Plantilla `card` |
| `<calendar>` | Calendario | `date_start` |
| `<graph>` | Gráfico | Campo de agrupación y medida |
| `<pivot>` | Tabla dinámica | Filas, columnas y medida |

## Atributos dinámicos

En Odoo 20 se escriben como **expresiones Python** que pueden usar los campos del registro:

```xml
<field name="price" readonly="state == 'done'" required="state == 'confirmed'"/>
<page string="Relacionados" invisible="not related_ids and state == 'done'">
<button name="action_confirm" type="object" string="Confirmar" invisible="state != 'draft'"/>
```

| Atributo | Efecto |
|----------|--------|
| `invisible="..."` | Oculta el elemento |
| `readonly="..."` | Solo lectura |
| `required="..."` | Obligatorio |
| `column_invisible="True"` | Oculta la **columna entera** en una lista |

!!! warning "El campo tiene que estar en la vista"
    Si una condición usa un campo (`state`), ese campo debe aparecer en la vista, aunque sea oculto: `<field name="state" invisible="1"/>`.

Operadores válidos: `==`, `!=`, `>`, `<`, `in`, `not in`, `and`, `or`, `not`.

## Vista lista

```xml
<list string="Productos" default_order="name"
      decoration-success="state == 'done'"
      decoration-danger="is_expired"
      decoration-muted="not active"
      multi_edit="1">
    <field name="name"/>
    <field name="code" optional="show"/>
    <field name="category_id"/>
    <field name="tag_ids" widget="many2many_tags" optional="hide"/>
    <field name="price" avg="Media"/>
    <field name="quantity" sum="Total uds."/>
    <field name="state" widget="badge"
           decoration-info="state == 'draft'" decoration-success="state == 'done'"/>
    <field name="active" column_invisible="True"/>
    <field name="is_expired" column_invisible="True"/>
    <button name="action_confirm" type="object" string="Confirmar" icon="check"
            invisible="state != 'draft'"/>
</list>
```

| Atributo | Dónde | Efecto |
|----------|-------|--------|
| `default_order="name desc"` | `<list>` | Orden por defecto |
| `editable="bottom"` / `"top"` | `<list>` | Se edita en la propia lista (nuevas filas abajo/arriba) |
| `multi_edit="1"` | `<list>` | Editar varios registros seleccionados a la vez |
| `create="0"`, `delete="0"` | `<list>`, `<form>`, `<kanban>` | Quita los botones de crear o borrar |
| `decoration-xxx="cond"` | `<list>` o `<field>` | Colorea la fila o la celda |
| `optional="show"` / `"hide"` | `<field>` | El usuario puede mostrar u ocultar la columna |
| `sum="Etiqueta"`, `avg="..."` | `<field>` | Total o media al pie de la columna |

Valores de `decoration-`: `success` (verde), `danger` (rojo), `warning` (naranja), `info` (azul), `primary`, `muted` (gris), `bf` (negrita), `it` (cursiva).

## Vista formulario

```xml
<form string="Producto">
    <header>
        <button name="action_confirm" type="object" string="Confirmar"
                class="btn-primary" invisible="state != 'draft'"/>
        <button name="action_done" type="object" string="Terminar"
                invisible="state != 'confirmed'"
                confirm="¿Seguro que quieres terminarlo?"/>
        <field name="state" widget="statusbar" statusbar_visible="draft,confirmed,done"/>
    </header>
    <sheet>
        <div class="oe_button_box" name="button_box">
            <button name="action_view_tags" type="object" class="oe_stat_button" icon="star">
                <field name="tag_count" widget="statinfo" string="Etiquetas"/>
            </button>
        </div>
        <widget name="web_ribbon" title="Archivado" bg_color="text-bg-danger" invisible="active"/>
        <field name="image" widget="image" class="oe_avatar"/>
        <div class="oe_title">
            <label for="name"/>
            <h1><field name="name" placeholder="Nombre del producto"/></h1>
        </div>
        <group>
            <group string="General">
                <field name="code"/>
                <field name="category_id" options="{'no_create': True}"/>
                <field name="active" invisible="1"/>
            </group>
            <group string="Precio">
                <field name="price"/>
                <field name="total"/>
            </group>
        </group>
        <notebook>
            <page string="Fechas" name="dates">
                <group>
                    <field name="date_release"/>
                </group>
            </page>
            <page string="Relacionados" name="related">
                <field name="related_ids">
                    <list>
                        <field name="name"/>
                        <field name="price"/>
                    </list>
                </field>
            </page>
        </notebook>
    </sheet>
    <chatter/>
</form>
```

| Elemento | Para qué sirve |
|----------|----------------|
| `<header>` | Barra superior: botones de acción y `statusbar` |
| `<sheet>` | La «hoja» blanca central |
| `<div class="oe_button_box">` | Zona de botones inteligentes (*smart buttons*) arriba a la derecha |
| `<div class="oe_title">` + `<h1>` | Título grande del registro |
| `<group>` | Organiza los campos con su etiqueta. Dos `<group>` dentro de otro = dos columnas |
| `<notebook>` + `<page>` | Pestañas |
| `<field>` de un X2many con `<list>` dentro | Define qué columnas se ven de la relación |
| `<chatter/>` | Mensajes, notas y seguimiento. Requiere `_inherit = ['mail.thread']` y `'mail'` en `depends` |
| `<widget name="web_ribbon">` | Cinta en la esquina (por ejemplo «Archivado») |

## Botones

```xml
<button name="action_confirm" type="object" string="Confirmar" class="btn-primary"/>
<button name="%(tag_action)d" type="action" string="Ver etiquetas"/>
```

| Atributo | Efecto |
|----------|--------|
| `type="object"` | Llama al **método Python** `name` del modelo |
| `type="action"` | Abre la **acción** cuyo id XML va en `name` con la forma `%(id_xml)d` |
| `class="btn-primary"` | Botón destacado (`btn-secondary` normal) |
| `icon="check"` | Icono (nombres de Material Symbols: `check`, `star`, `close`, `edit`, `delete`, `calendar_today`...) |
| `confirm="¿Seguro?"` | Pide confirmación antes de ejecutar |
| `invisible="..."` | Mostrarlo solo en ciertos estados |

El método Python del botón:

```python
def action_confirm(self):
    self.write({'state': 'confirmed'})
```

Si un método de botón **devuelve una acción** (un diccionario), Odoo la abre. Así funcionan los *smart buttons*:

```python
def action_view_tags(self):
    return {
        'type': 'ir.actions.act_window',
        'name': 'Etiquetas',
        'res_model': 'ref_demo.tag',
        'view_mode': 'list,form',
        'domain': [('id', 'in', self.tag_ids.ids)],
    }
```

!!! warning "Iconos"
    Odoo 20 usa iconos **Material Symbols** (`icon="check"`). Los de FontAwesome (`icon="fa-check"`, `<span class="fa fa-star"/>`) que verás en tutoriales antiguos se ven mal o no se ven. Buscador de nombres: [Material Symbols](https://fonts.google.com/icons).

## Vista kanban

Odoo 20 usa una plantilla llamada **`card`**: basta con poner los campos dentro.

```xml
<kanban default_group_by="state" highlight_color="color">
    <templates>
        <t t-name="card">
            <field name="name" class="fw-bold fs-5"/>
            <field name="category_id"/>
            <field name="tag_ids" widget="many2many_tags" options="{'color_field': 'color'}"/>
            <footer>
                <field name="priority" widget="priority"/>
                <field name="price" class="ms-auto"/>
            </footer>
        </t>
    </templates>
</kanban>
```

| Elemento / atributo | Efecto |
|---------------------|--------|
| `<t t-name="card">` | La tarjeta. **Obligatoria**: sin ella, error «Missing 'card' template» |
| `<footer>` | Parte inferior de la tarjeta |
| `default_group_by="state"` | Columnas agrupadas por ese campo |
| `highlight_color="color"` | Franja de color según un campo Integer |
| `class="fw-bold fs-5"`, `ms-auto`... | Clases de Bootstrap para negrita, tamaño o alinear a la derecha |

Tarjeta con imagen a la izquierda y menú de opciones:

```xml
<kanban>
    <templates>
        <t t-name="menu">
            <a role="menuitem" type="open" class="dropdown-item">Abrir</a>
            <a role="menuitem" type="delete" class="dropdown-item">Borrar</a>
        </t>
        <t t-name="card" class="flex-row">
            <aside>
                <field name="image" widget="image" options="{'img_class': 'object-fit-cover'}"/>
            </aside>
            <main class="ms-2">
                <field name="name" class="fw-bold"/>
                <field name="price"/>
            </main>
        </t>
    </templates>
</kanban>
```

## Vista de búsqueda

```xml
<search>
    <field name="name"/>
    <field name="category_id"/>
    <field name="name" string="Nombre o código"
           filter_domain="['|', ('name', 'ilike', self), ('code', 'ilike', self)]"/>
    <separator/>
    <filter string="Borrador" name="draft" domain="[('state', '=', 'draft')]"/>
    <filter string="Hechos" name="done" domain="[('state', '=', 'done')]"/>
    <separator/>
    <filter string="Mis productos" name="my" domain="[('user_id', '=', uid)]"/>
    <filter string="Fecha de alta" name="date_release" date="date_release"/>
    <filter string="Archivados" name="inactive" domain="[('active', '=', False)]"/>
    <group>
        <filter string="Categoría" name="group_category" context="{'group_by': 'category_id'}"/>
        <filter string="Mes de alta" name="group_month" context="{'group_by': 'date_release:month'}"/>
    </group>
</search>
```

| Elemento | Efecto |
|----------|--------|
| `<field>` | Campo por el que se puede buscar escribiendo |
| `filter_domain` | Búsqueda personalizada; `self` es el texto escrito |
| `<filter domain="...">` | Filtro predefinido. Los dominios se explican en [R3](r3_dominios_contexto_orm.md#dominios) |
| `<filter date="campo">` | Filtro de fechas con meses, trimestres y años automáticos |
| `<separator/>` | Filtros en **distintos** grupos se combinan con Y; en el **mismo** grupo, con O |
| `context="{'group_by': ...}"` | Agrupar por. Con fechas: `campo:day`, `:week`, `:month`, `:quarter`, `:year` |
| `uid` | Id del usuario conectado |

Para que un filtro venga **activado al abrir**, se usa el contexto de la acción: `{'search_default_draft': 1}` (ver [R3](r3_dominios_contexto_orm.md#contexto)).

## Calendario, gráfico y pivot

```xml
<calendar date_start="date_release" date_stop="date_expiry" color="category_id" mode="month">
    <field name="name"/>
    <field name="price"/>
</calendar>

<graph type="bar">                              <!-- bar, line, pie -->
    <field name="category_id"/>
    <field name="total" type="measure"/>
</graph>

<pivot>
    <field name="category_id" type="row"/>
    <field name="state" type="col"/>
    <field name="total" type="measure"/>
</pivot>
```

Recuerda añadir estos tipos al `view_mode` de la acción: `list,kanban,form,calendar,graph,pivot`.

## Widgets más útiles

Se indican con `widget="..."` en el `<field>`. Algunos aceptan `options="{...}"`.

| Widget | Tipo de campo | Qué muestra |
|--------|---------------|-------------|
| `statusbar` | Selection, Many2one | Barra de estados (en `<header>`) |
| `badge` | Selection, Many2one | Etiqueta de color (en listas) |
| `priority` | Selection | Estrellas |
| `progressbar` | Float, Integer | Barra de progreso (0-100) |
| `boolean_toggle` | Boolean | Interruptor |
| `many2many_tags` | Many2many | Etiquetas. `options="{'color_field': 'color'}"` |
| `many2many_checkboxes` | Many2many | Casillas de verificación |
| `many2one_avatar_user` | Many2one a `res.users` | Usuario con su foto |
| `image` | Image, Binary | Imagen. `class="oe_avatar"` en formularios |
| `monetary` | Monetary, Float | Importe con símbolo de moneda |
| `float_time` | Float | Horas en formato `hh:mm` |
| `percentage` / `percentpie` | Float | Porcentaje / gráfico circular |
| `handle` | Integer (`sequence`) | Asa para reordenar arrastrando |
| `color_picker` | Integer | Selector de color |
| `email`, `url`, `phone` | Char | Enlace clicable |
| `html` | Html | Editor de texto con formato |
| `radio` | Selection | Botones de opción |
| `statinfo` | Integer, Float | Número dentro de un *smart button* |

Opciones para Many2one: `options="{'no_create': True}"` (no permite crear desde el desplegable) y `options="{'no_open': True}"` (no muestra el enlace al registro).
