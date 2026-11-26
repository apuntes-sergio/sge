---
title: "R1. Campos y modelos"
description: Chuleta de consulta rápida de modelos y campos en Odoo 20
---

# R1. Campos y modelos

Página de **consulta rápida**. No hay que estudiarla: vuelve aquí cuando el tutorial te mande o cuando necesites recordar un parámetro. Todo el código está probado en Odoo 20.

!!! note "Documentación oficial"
    Referencia completa: [ORM API de Odoo 20](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html).

## Tipos de modelo

| Clase | Guarda en BD | Uso típico |
|-------|--------------|------------|
| `models.Model` | Sí, permanente | Datos de negocio (tareas, platos, pedidos) |
| `models.TransientModel` | Sí, pero se borra periódicamente | Asistentes (*wizards*) |
| `models.AbstractModel` | No tiene tabla | Comportamiento reutilizable que heredan otros modelos (por ejemplo `mail.thread`) |

## Atributos del modelo

```python
class Product(models.Model):
    _name = 'ref_demo.product'          # Nombre técnico (tabla ref_demo_product)
    _description = 'Producto'           # Obligatorio en la práctica: sin él, aviso en el log
    _order = 'date_release desc, name'  # Orden por defecto en listas y búsquedas
    _rec_name = 'name'                  # Campo que se muestra en los Many2one (por defecto 'name')
    _inherit = ['mail.thread']          # Herencia (aquí: añade el chatter)
```

## Campos automáticos

Odoo los crea en todos los modelos, no hace falta declararlos:

| Campo | Contenido |
|-------|-----------|
| `id` | Identificador numérico |
| `create_date` / `create_uid` | Cuándo y quién creó el registro |
| `write_date` / `write_uid` | Cuándo y quién lo modificó por última vez |
| `display_name` | Texto con el que se muestra el registro (calculado a partir de `_rec_name`) |

Campos con **nombre especial**: si los declaras, Odoo les da un comportamiento extra.

| Campo | Comportamiento |
|-------|----------------|
| `name` | Se usa por defecto como `_rec_name` |
| `active` (Boolean) | Si es `False`, el registro queda **archivado** y desaparece de las búsquedas |
| `sequence` (Integer) | Permite ordenar arrastrando con el widget `handle` |
| `state` (Selection) | Convención para el estado; se combina con el widget `statusbar` |
| `company_id` | Multiempresa |

## Campos básicos

| Tipo | Ejemplo | Notas |
|------|---------|-------|
| `Char` | `fields.Char(string='Nombre', size=100)` | Texto de una línea |
| `Text` | `fields.Text(string='Descripción')` | Texto multilínea, sin formato |
| `Html` | `fields.Html(string='Notas')` | Texto con formato (editor) |
| `Integer` | `fields.Integer(string='Cantidad', default=1)` | |
| `Float` | `fields.Float(string='Precio', digits=(10, 2))` | `digits=(total, decimales)` |
| `Monetary` | `fields.Monetary(currency_field='currency_id')` | Necesita un Many2one a `res.currency` |
| `Boolean` | `fields.Boolean(string='Destacado')` | |
| `Date` | `fields.Date(string='Fecha de alta')` | |
| `Datetime` | `fields.Datetime(string='Última revisión')` | Se guarda en UTC |
| `Selection` | ver abajo | Lista cerrada de opciones |
| `Binary` | `fields.Binary(attachment=True)` | Fichero; añade un `Char` para guardar el nombre |
| `Image` | `fields.Image(max_width=256, max_height=256)` | Redimensiona automáticamente |

```python
state = fields.Selection(
    [('draft', 'Borrador'), ('confirmed', 'Confirmado'), ('done', 'Hecho')],
    string='Estado', default='draft', required=True,
)
```

En una `Selection` se guarda la **clave** (`'draft'`) y se muestra la **etiqueta** (`'Borrador'`).

## Parámetros comunes

| Parámetro | Qué hace |
|-----------|----------|
| `string` | Etiqueta visible. **Ponla siempre**: si no, Odoo genera una en inglés a partir del nombre (`price_with_tax` → «Price With Tax») |
| `required=True` | Obligatorio (también `NOT NULL` en la BD) |
| `readonly=True` | Solo lectura en la interfaz |
| `default` | Valor inicial (ver [Valores por defecto](#valores-por-defecto)) |
| `help` | Texto de ayuda al pasar el ratón |
| `index=True` | Crea un índice en la BD (búsquedas más rápidas) |
| `copy=False` | No se copia al **duplicar** el registro |
| `groups='base.group_system'` | Solo visible para ese grupo |
| `tracking=True` | Registra los cambios en el chatter (requiere `_inherit = ['mail.thread']`) |
| `aggregator='sum'` | Cómo se agrega al agrupar: `sum`, `avg`, `min`, `max`, `count`... |
| `translate=True` | Texto traducible (Char, Text, Html) |

## Campos relacionales

| Tipo | Relación | Ejemplo |
|------|----------|---------|
| `Many2one` | Muchos de este → uno de otro | `category_id = fields.Many2one('ref_demo.category')` |
| `One2many` | Inversa de un Many2one | `product_ids = fields.One2many('ref_demo.product', 'category_id')` |
| `Many2many` | Muchos ↔ muchos | `tag_ids = fields.Many2many('ref_demo.tag')` |

!!! tip "Convención de nombres"
    Many2one terminado en `_id`; One2many y Many2many terminados en `_ids`.

### Many2one y `ondelete`

```python
category_id = fields.Many2one(
    'ref_demo.category', string='Categoría',
    ondelete='restrict',   # Qué pasa al borrar la categoría
    index=True,
)
```

| `ondelete` | Al borrar el registro relacionado... |
|------------|--------------------------------------|
| `set null` | El campo se queda vacío. **Es el valor por defecto** |
| `restrict` | Se impide el borrado (es el valor por defecto si el campo es `required=True`) |
| `cascade` | Se borran también los registros que apuntan a él |

!!! warning "Combinación prohibida"
    `required=True` con `ondelete='set null'` da error al instalar: un campo obligatorio no puede quedarse vacío.

### One2many

Necesita que exista el Many2one en el otro modelo. El segundo parámetro es el **nombre de ese Many2one**:

```python
# En ref_demo.category
product_ids = fields.One2many('ref_demo.product', 'category_id', string='Productos')
```

### Many2many

Forma corta (Odoo crea la tabla intermedia):

```python
tag_ids = fields.Many2many('ref_demo.tag', string='Etiquetas')
```

Forma explícita, **obligatoria** cuando un modelo se relaciona consigo mismo o hay dos Many2many entre los mismos modelos:

```python
related_ids = fields.Many2many(
    'ref_demo.product',               # Modelo destino
    'ref_demo_product_related_rel',   # Tabla intermedia
    'product_id',                     # Columna que apunta a este modelo
    'related_id',                     # Columna que apunta al otro
    string='Relacionados',
)
```

### Campos `related`

Muestran un campo de un registro relacionado. No se guardan en la BD (salvo `store=True`):

```python
category_name = fields.Char(related='category_id.name', string='Nombre categoría')
```

### Escribir en relaciones X2many: `Command`

Para modificar un One2many o Many2many desde Python o en datos XML:

```python
from odoo import Command

record.write({'tag_ids': [Command.set([tag1.id, tag2.id])]})
```

| Comando | Efecto | Tupla antigua equivalente |
|---------|--------|---------------------------|
| `Command.create({...})` | Crea un registro nuevo y lo vincula | `(0, 0, {...})` |
| `Command.update(id, {...})` | Modifica un registro vinculado | `(1, id, {...})` |
| `Command.delete(id)` | Borra el registro de la BD | `(2, id, 0)` |
| `Command.unlink(id)` | Lo desvincula (no lo borra) | `(3, id, 0)` |
| `Command.link(id)` | Vincula un registro existente | `(4, id, 0)` |
| `Command.clear()` | Desvincula todos | `(5, 0, 0)` |
| `Command.set([ids])` | Sustituye todos por esa lista | `(6, 0, [ids])` |

Las tuplas siguen funcionando en Odoo 20 y las verás en mucho código, pero `Command` se lee mejor.

## Campos computados

```python
total = fields.Float(compute='_compute_total', store=True)

@api.depends('quantity', 'price')
def _compute_total(self):
    for record in self:                      # Siempre recorrer self
        record.total = record.quantity * record.price
```

| Parámetro | Qué hace |
|-----------|----------|
| `compute='_metodo'` | Método que calcula el valor. **Debe asignar valor a todos los registros** |
| `store=True` | Se guarda en la BD: se puede buscar, agrupar y ordenar. Se recalcula solo cuando cambian los campos de `@api.depends` |
| `inverse='_metodo'` | Permite **editar** el campo computado; el método actualiza los campos de origen |
| `search='_metodo'` | Permite **buscar** por un campo computado no almacenado |

`@api.depends` admite campos de relaciones: `@api.depends('tag_ids')`, `@api.depends('category_id.name')`.

!!! warning "Computado almacenado que depende de la fecha de hoy"
    Si un campo `store=True` usa `fields.Date.today()`, **no** se recalcula al cambiar de día (solo cuando cambian sus dependencias). Para eso, déjalo sin almacenar y añade un método `search` si necesitas filtrar por él.

Ejemplo de `inverse`:

```python
price_with_tax = fields.Float(compute='_compute_price_with_tax', inverse='_inverse_price_with_tax')

@api.depends('price')
def _compute_price_with_tax(self):
    for record in self:
        record.price_with_tax = record.price * 1.21

def _inverse_price_with_tax(self):
    for record in self:
        record.price = record.price_with_tax / 1.21
```

??? example "Ampliación: método `search` para un computado no almacenado"
    ```python
    is_expired = fields.Boolean(compute='_compute_is_expired', search='_search_is_expired')

    @api.depends('date_expiry')
    def _compute_is_expired(self):
        today = fields.Date.context_today(self)
        for record in self:
            record.is_expired = bool(record.date_expiry) and record.date_expiry < today

    def _search_is_expired(self, operator, value):
        today = fields.Date.context_today(self)
        if operator not in ('in', 'not in'):
            return NotImplemented
        if (operator == 'in') == (True in value):
            return [('date_expiry', '<', today)]
        return ['|', ('date_expiry', '=', False), ('date_expiry', '>=', today)]
    ```

    En Odoo 20 el método recibe las búsquedas ya normalizadas: `('is_expired', '=', True)` llega como `operator='in'` y `value={True}`.

## Valores por defecto

```python
quantity = fields.Integer(default=1)                                     # Valor fijo
date_release = fields.Date(default=fields.Date.context_today)            # Función sin paréntesis
last_check = fields.Datetime(default=fields.Datetime.now)
user_id = fields.Many2one('res.users', default=lambda self: self.env.user)
date_expiry = fields.Date(default=lambda self: fields.Date.context_today(self) + timedelta(days=30))
```

!!! danger "Sin paréntesis"
    `default=fields.Date.today()` (con paréntesis) se evalúa **una sola vez**, al arrancar Odoo: todos los registros tendrían la fecha del día en que se arrancó el servidor. Pasa la función (`fields.Date.context_today`) o usa `lambda`.

También se pueden dar valores por defecto desde el **contexto** de una acción (`default_quantity`): ver [R3](r3_dominios_contexto_orm.md#contexto).

## Restricciones

### En Python: `@api.constrains`

```python
from odoo.exceptions import ValidationError

@api.constrains('date_release', 'date_expiry')
def _check_dates(self):
    for record in self:
        if record.date_release and record.date_expiry and record.date_expiry < record.date_release:
            raise ValidationError('La caducidad no puede ser anterior al alta.')
```

Se comprueba al crear o modificar alguno de los campos indicados. Solo admite campos del propio modelo (no `category_id.name`).

### En la base de datos: `models.Constraint`

```python
class Tag(models.Model):
    _name = 'ref_demo.tag'
    ...
    _name_unique = models.Constraint('UNIQUE(name)', 'Ya existe una etiqueta con ese nombre.')
    _color_positive = models.Constraint('CHECK(color >= 0)', 'El color no puede ser negativo.')
```

| | `@api.constrains` | `models.Constraint` |
|---|---|---|
| Dónde se comprueba | Python | PostgreSQL |
| Lógica | Cualquiera | `UNIQUE`, `CHECK` |
| Ideal para | Reglas de negocio | Unicidad y límites simples |

!!! danger "`_sql_constraints` ya no funciona"
    En Odoo 20 la forma antigua `_sql_constraints = [...]` **se ignora**: solo aparece un aviso en el log y la restricción no se crea. Ver [R4](r4_odoo20_vs_anteriores.md).

## Métodos que se sobrescriben a menudo

```python
@api.model_create_multi
def create(self, vals_list):                 # Recibe una LISTA de diccionarios
    for vals in vals_list:
        if not vals.get('code') and vals.get('name'):
            vals['code'] = vals['name'][:3].upper()
    return super().create(vals_list)

def write(self, vals):                       # Un diccionario, se aplica a todo self
    if 'price' in vals:
        vals['last_check'] = fields.Datetime.now()
    return super().write(vals)

@api.ondelete(at_uninstall=False)            # Validar antes de borrar
def _unlink_except_done(self):
    if any(record.state == 'done' for record in self):
        raise ValidationError('No se puede borrar un producto hecho.')
```

!!! tip "Siempre `super()`"
    Llama siempre a `super()` y devuelve su resultado. Para impedir borrados, Odoo recomienda `@api.ondelete` en lugar de sobrescribir `unlink()`.
