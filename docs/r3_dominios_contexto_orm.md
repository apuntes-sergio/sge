---
title: "R3. Dominios, contexto y ORM rápido"
description: Chuleta de consulta rápida de dominios, contexto, acciones, menús y métodos del ORM en Odoo 20
---

# R3. Dominios, contexto y ORM rápido

Página de **consulta rápida**. Todo el código está probado en Odoo 20 con el modelo de ejemplo de [R1](r1_campos_modelos.md).

!!! note "Documentación oficial"
    [ORM API](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html) · [Actions](https://www.odoo.com/documentation/20.0/developer/reference/backend/actions.html) · [Data files](https://www.odoo.com/documentation/20.0/developer/reference/backend/data.html)

!!! tip "Probar el ORM sin tocar el módulo"
    La consola de Odoo permite ejecutar Python con el entorno ya cargado (`env`):

    ```bash
    docker exec -it odoo_dev_dam odoo shell -d NOMBRE_BD --no-http
    ```

    ```python
    >>> env['ref_demo.product'].search([]).mapped('name')
    ['Apple', 'Bread', 'Water']
    >>> env.cr.commit()   # Solo si quieres guardar los cambios que hayas hecho
    ```

    Para salir, `exit()`.

## Dominios

Un dominio es una **lista de condiciones** para filtrar registros. Se usa en búsquedas, filtros, acciones, campos relacionales y seguridad.

```python
[('state', '=', 'draft'), ('price', '>', 1)]    # Condiciones seguidas = Y
```

Cada condición es una tupla `('campo', 'operador', valor)`.

### Operadores

| Operador | Significado | Ejemplo |
|----------|-------------|---------|
| `=`, `!=` | Igual, distinto | `('state', '=', 'draft')` |
| `>`, `>=`, `<`, `<=` | Comparación | `('price', '>', 1)` |
| `in`, `not in` | Está (o no) en la lista | `('state', 'in', ['draft', 'confirmed'])` |
| `ilike`, `not ilike` | Contiene el texto (sin distinguir mayúsculas) | `('name', 'ilike', 'app')` |
| `like` | Contiene el texto (distingue mayúsculas) | `('name', 'like', 'App')` |
| `=ilike` | Patrón SQL: `%` = cualquier texto | `('name', '=ilike', 'a%')` (empieza por «a») |
| `any`, `not any` | Algún registro relacionado cumple... | `('tag_ids', 'any', [('name', '=', 'red')])` |
| `=?` | Igual, pero si el valor es vacío la condición se ignora | `('user_id', '=?', user_id)` |
| `child_of` | Él o sus descendientes (modelos con jerarquía `parent_id`) | `('category_id', 'child_of', cat.id)` |

Más casos frecuentes:

```python
('category_id', '=', False)          # Sin categoría
('category_id', '!=', False)         # Con categoría
('category_id.name', '=', 'Food')    # Campo de un registro relacionado (con punto)
('user_id', '=', uid)                # En XML: usuario conectado
```

### Operadores lógicos

Se escriben **delante** de las condiciones que unen (notación polaca):

- `'&'` = **Y**. Une 2 condiciones. Es el valor por defecto: no hace falta ponerlo.
- `'|'` = **O**. Une 2 condiciones.
- `'!'` = **NO**. Afecta a 1 condición.

```python
['&', ('price', '>', 0), ('state', '=', 'draft')]      # Y (igual que sin el '&')
['|', ('price', '<', 1.2), ('name', '=', 'Apple')]     # O
['!', ('state', '=', 'done')]                          # NO
['|', '|', A, B, C]                                    # A O B O C
[A, '|', B, C]                                         # A Y (B O C)
```

??? example "Ampliación: la clase `Domain`"
    En Python también se pueden construir dominios combinándolos con operadores, sin la notación polaca:

    ```python
    from odoo.fields import Domain

    domain = Domain('price', '>', 1) & Domain('state', '=', 'draft')
    domain = Domain('price', '>', 1) | ~Domain('state', '=', 'done')   # ~ = NO
    records = env['ref_demo.product'].search(domain)
    ```

### Dónde se usan

```xml
<!-- Acción: solo muestra estos registros -->
<field name="domain">[('state', '!=', 'done')]</field>

<!-- Filtro de la vista de búsqueda -->
<filter string="Borrador" name="draft" domain="[('state', '=', 'draft')]"/>
```

```python
# Campo relacional: limita lo que se puede elegir en el desplegable
user_id = fields.Many2one('res.users', domain=[('share', '=', False)])

# Búsqueda en Python
env['ref_demo.product'].search([('price', '>', 1)])
```

## Contexto

El contexto es un **diccionario** que viaja con cada operación y modifica su comportamiento (idioma, valores por defecto, filtros...).

### En una acción

```xml
<field name="context">{'search_default_draft': 1, 'default_quantity': 5}</field>
```

| Clave | Efecto |
|-------|--------|
| `default_CAMPO` | Valor por defecto al crear desde esa acción (`default_quantity`) |
| `search_default_FILTRO` | Activa el filtro con ese `name` al abrir (`search_default_draft`) |
| `search_default_CAMPO` | Rellena la búsqueda por ese campo |
| `group_by` | Agrupa al abrir |
| `active_test: False` | Incluye los registros archivados |

### En Python

```python
self.env.context                                   # Leer todo el contexto
self.env.context.get('default_quantity')           # Leer una clave
records.with_context(active_test=False).search([]) # Cambiarlo para una operación
```

Cuando una acción se abre desde un registro, el contexto incluye `active_id`, `active_ids` y `active_model`. Se usa mucho en los asistentes (*wizards*).

## Acciones

```xml
<record id="product_action" model="ir.actions.act_window">
    <field name="name">Productos</field>
    <field name="res_model">ref_demo.product</field>
    <field name="view_mode">list,kanban,form</field>
    <field name="context">{'search_default_draft': 1}</field>
    <field name="domain">[]</field>
    <field name="help" type="html">
        <p class="o_view_nocontent_smiling_face">Crea tu primer producto</p>
    </field>
</record>
```

| Campo | Qué indica |
|-------|------------|
| `res_model` | Modelo que abre |
| `view_mode` | Vistas disponibles, en orden (la primera se abre por defecto) |
| `view_id` | Vista concreta (si hay varias del mismo tipo): `<field name="view_id" ref="product_view_kanban_image"/>` |
| `domain` | Filtro fijo, el usuario no puede quitarlo |
| `context` | Ver [Contexto](#contexto) |
| `target` | `current` (normal) o `new` (ventana emergente, para *wizards*) |
| `help` | Mensaje cuando la lista está vacía |

Desde Python, un método de botón puede **devolver** la misma acción como diccionario (ver [R2 → Botones](r2_vistas_widgets.md#botones)).

## Menús

```xml
<menuitem id="menu_root" name="Ref Demo" sequence="10"/>
<menuitem id="menu_products" name="Productos" parent="menu_root" action="product_action" sequence="10"/>
<menuitem id="menu_config" name="Configuración" parent="menu_root" sequence="90"/>
<menuitem id="menu_tags" name="Etiquetas" parent="menu_config" action="tag_action"/>
```

- Menú **sin `parent`**: aplicación (aparece en la pantalla principal).
- Menú **con `action`**: abre algo. Menú sin acción: solo agrupa submenús.
- `sequence`: orden (menor = antes).
- `groups="base.group_system"`: solo lo ven esos grupos.
- Los menús deben cargarse **después** de las acciones a las que apuntan (orden de `data` en el manifest).

## Datos XML

```xml
<record id="category_food" model="ref_demo.category">
    <field name="name">Food</field>
</record>
<record id="product_apple" model="ref_demo.product">
    <field name="name">Apple</field>
    <field name="price">2.0</field>
    <field name="category_id" ref="category_food"/>                          <!-- Many2one -->
    <field name="tag_ids" eval="[Command.set([ref('tag_red'), ref('tag_blue')])]"/>  <!-- X2many -->
    <field name="date_release" eval="(DateTime.today() - relativedelta(days=7)).strftime('%Y-%m-%d')"/>
</record>
```

| Atributo | Uso |
|----------|-----|
| `ref="id_xml"` | Apunta a otro registro por su id XML (de tu módulo o `modulo.id`, como `base.group_user`) |
| `eval="..."` | Evalúa Python: números, `True`, listas, `ref('...')`, `Command`... |
| `noupdate="1"` en `<odoo>` | Los datos no se sobrescriben al actualizar el módulo (útil en datos que el usuario modifica) |

## ORM rápido

### Entorno

```python
self.env['ref_demo.product']                # Acceder a un modelo
self.env.user                               # Usuario conectado
self.env.company                            # Empresa actual
self.env.ref('base.group_user')             # Registro por su id XML
self.env.user.has_group('base.group_user')  # ¿Pertenece al grupo?
```

### Recordsets

Todo en el ORM es un **conjunto de registros** (*recordset*), aunque tenga uno o ninguno. Por eso los métodos recorren `self` con `for`.

```python
products = env['ref_demo.product'].search([])
len(products)                  # Cuántos hay
products.ids                   # Lista de ids
bool(products)                 # False si está vacío
product in products            # Pertenencia
product.ensure_one()           # Error si no hay exactamente uno
products | others              # Unión
products & others              # Intersección
products - others              # Diferencia
```

### CRUD

```python
P = self.env['ref_demo.product']

P.create({'name': 'Apple', 'price': 2})                        # Crear uno
P.create([{'name': 'Water'}, {'name': 'Bread'}])               # Crear varios
P.search([('price', '>', 1)], order='price desc', limit=5)     # Buscar
P.search_count([('state', '=', 'draft')])                      # Contar
P.browse(7)                                                    # Por id
P.browse(99999).exists()                                       # Vacío si no existe
products.write({'state': 'done'})                              # Modificar todos
product.price = 3                                              # Modificar uno
products.unlink()                                              # Borrar
product.copy({'name': 'Apple copy'})                           # Duplicar
products.action_archive()                                      # Archivar (campo active)
```

### Filtrar, transformar y ordenar

```python
products.filtered(lambda p: p.price > 1)        # Los que cumplen la condición
products.filtered('is_featured')                # Atajo para un Boolean
products.mapped('name')                         # ['Apple', 'Bread', ...]
products.mapped('category_id')                  # Recordset de categorías (sin repetir)
products.mapped('category_id.name')
products.sorted('price', reverse=True)          # Ordenar
products.sorted(key=lambda p: p.name)
products.grouped('category_id')                 # {categoría: recordset de productos}
```

### Decoradores

| Decorador | Uso |
|-----------|-----|
| `@api.depends('campo', 'rel_id.campo')` | Campos computados |
| `@api.constrains('campo')` | Validaciones |
| `@api.onchange('campo')` | Reacciona en el formulario **antes de guardar** |
| `@api.model` | Método que no depende de registros concretos |
| `@api.model_create_multi` | Sobrescribir `create` (recibe una lista) |
| `@api.ondelete(at_uninstall=False)` | Validar antes de borrar |

```python
@api.onchange('category_id')
def _onchange_category_id(self):
    if self.category_id and not self.code:
        self.code = self.category_id.name[:3].upper()
```

!!! tip "`onchange` o `compute`"
    Si un valor **siempre** se deduce de otros, usa un campo computado. Usa `onchange` solo para **sugerir** un valor que el usuario puede cambiar.

### Fechas

```python
from datetime import timedelta
from dateutil.relativedelta import relativedelta
from odoo.tools import date_utils

fields.Date.today()                                 # Hoy (date)
fields.Date.context_today(self)                     # Hoy en la zona horaria del usuario
fields.Datetime.now()                               # Ahora (datetime, UTC)
fields.Date.to_date('2026-01-31')                   # Texto → date
fields.Date.to_string(fecha)                        # date → texto 'AAAA-MM-DD'
fecha + timedelta(days=7)                           # Sumar días
fecha + relativedelta(months=1)                     # Sumar meses (31-ene + 1 mes = 28-feb)
(fecha_fin - fecha_inicio).days                     # Diferencia en días
date_utils.start_of(fecha, 'month')                 # Primer día del mes
date_utils.end_of(fecha, 'month')                   # Último día del mes
```

### Excepciones

```python
from odoo.exceptions import UserError, ValidationError, AccessError

raise UserError('No puedes confirmar un producto sin precio.')    # Error de uso
raise ValidationError('La fecha no es válida.')                   # Datos incorrectos (en constrains)
raise AccessError('No tienes permiso.')                           # Permisos
```

Todas muestran una ventana con el mensaje y **deshacen** los cambios de la operación.

### Permisos en código

```python
self.env.user.has_group('base.group_system')   # Comprobar grupo
records.check_access('write')                  # Lanza AccessError si no puede
records.sudo().write({...})                    # Saltarse los permisos (¡con cuidado!)
```
