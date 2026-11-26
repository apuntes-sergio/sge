---
title: "R4. Odoo 20 frente a versiones anteriores"
description: Qué código antiguo encontrarás en internet o te dará la IA y cómo se escribe en Odoo 20
---

# R4. Odoo 20 frente a versiones anteriores

Casi todo el código de Odoo que encontrarás en internet (foros, vídeos, repositorios) y buena parte del que te genere una IA está escrito para **versiones anteriores**. Mucho de ese código **no funciona** en Odoo 20, y a veces falla sin dar ningún error.

Usa esta tabla para **traducir** lo que encuentres. Cada fila está comprobada en Odoo 20.

!!! danger "Antes de copiar código, comprueba la versión"
    Si ves `<tree>`, `attrs=`, `kanban-box` o `ir.model.access.csv`, ese código es de una versión antigua. No lo copies tal cual: búscalo en esta tabla.

## Vistas (XML)

| Lo verás así (antiguo) | En Odoo 20 | Qué pasa si usas lo antiguo |
|------------------------|------------|-----------------------------|
| `<tree>` | `<list>` | **Error al instalar**: «Invalid view type: 'tree'» |
| `view_mode` con `tree,form` | `list,form` | Se instala, pero al abrir el menú: «View types not defined tree found in act_window action» |
| `attrs="{'invisible': [('state', '=', 'done')]}"` | `invisible="state == 'done'"` | **Error al instalar**: «Since 17.0, the "attrs" and "states" attributes are no longer used» |
| `states="draft"` en un botón | `invisible="state != 'draft'"` | **Error al instalar** (el mismo) |
| `attrs` con `readonly` o `required` | `readonly="..."`, `required="..."` | **Error al instalar** |
| `invisible="1"` para ocultar una columna de lista | `column_invisible="True"` | Se instala, pero la cabecera de la columna sigue apareciendo (con las celdas vacías) |
| Kanban con `<t t-name="kanban-box">` | `<t t-name="card">` | Se instala, pero la vista **falla al abrirla**: «Missing 'card' template» |
| `oe_kanban_global_click`, `kanban_image()`, `record.campo.raw_value` para mostrar campos | `<field name="..."/>` dentro de `card` | Plantilla antigua, ver fila anterior |
| `<div class="oe_chatter">` con `message_ids`... | `<chatter/>` | Se instala, pero en lugar del chatter salen tablas con los mensajes en bruto |
| `icon="fa-check"`, `<i class="fa fa-star"/>` | `icon="check"` (Material Symbols) | Iconos que se ven mal o no se ven |

Ver [R2 → Vistas y widgets](r2_vistas_widgets.md).

## Modelos y campos (Python)

| Lo verás así (antiguo) | En Odoo 20 | Qué pasa si usas lo antiguo |
|------------------------|------------|-----------------------------|
| `_sql_constraints = [('name_uniq', 'unique(name)', 'msg')]` | `_name_unique = models.Constraint('UNIQUE(name)', 'msg')` | **Se ignora**: solo un aviso en el log y la restricción no se crea |
| `group_operator='sum'` | `aggregator='sum'` | Se ignora con un aviso «unknown parameter» |
| `def name_get(self)` | `_compute_display_name` (o `_rec_name`) | No se llama nunca |
| `@api.multi`, `@api.one` | Nada: los métodos ya trabajan con recordsets | **Error al cargar** (no existen desde Odoo 13) |
| `@api.returns(...)` | Nada | **Error al cargar** (ya no existe) |
| `@api.model` + `def create(self, vals)` | `@api.model_create_multi` + `def create(self, vals_list)` | **Error al crear** cualquier registro: `TypeError: list indices must be integers...` (Odoo siempre le pasa una lista) |
| `super(MiClase, self).metodo()` | `super().metodo()` | Funciona, pero es sintaxis de Python 2 |
| `(6, 0, [ids])`, `(4, id)`... | `Command.set([ids])`, `Command.link(id)` | Siguen funcionando, pero se leen peor |
| `default=fields.Date.today()` (con paréntesis) | `default=fields.Date.context_today` | Fecha fija del día en que arrancó Odoo (error de siempre, no de versión) |

Ver [R1 → Campos y modelos](r1_campos_modelos.md).

## Seguridad

| Lo verás así (antiguo) | En Odoo 20 | Qué pasa si usas lo antiguo |
|------------------------|------------|-----------------------------|
| `security/ir.model.access.csv` con `perm_read,perm_write,...` | `security/ir.access.csv` con `operation` (`crud`, `r`, `cru`...) | **Error al instalar**: el modelo `ir.model.access` ya no existe |
| Reglas de registro (`ir.rule`) en XML | Columna `domain` de `ir.access.csv` | **Error al instalar**: el modelo `ir.rule` ya no existe |
| Línea de permisos **sin grupo** = acceso para todos | Sin grupo = **restricción** para todos | Nadie ve los datos |
| `category_id` en `res.groups` | `privilege_id` (modelo `res.groups.privilege`) | **Error al instalar**: campo inexistente |
| `groups_id` en `res.users` | `group_ids` | **Error**: campo inexistente |
| `self.user_has_groups('...')` | `self.env.user.has_group('...')` | **Error**: el método no existe |
| `check_access_rights('write')` + `check_access_rule('write')` | `check_access('write')` | **Error**: el método no existe |

Formato de `ir.access.csv` en Odoo 20:

```csv
id,name,model_id,group_id/id,operation,domain
access_ref_demo_product,ref_demo.product,ref_demo.product,base.group_user,crud,
```

## Manifest y comandos

| Lo verás así (antiguo) | En Odoo 20 |
|------------------------|------------|
| `'version': '17.0.1.0.0'` (u otra serie) | `'version': '20.0.1.0.0'` |
| `'data': ['security/ir.model.access.csv', ...]` | `'data': ['security/ir.access.csv', ...]` |
| Sin `'license'` ni `'author'` | Añádelos: si faltan, Odoo lo avisa en el log |
| Generar con `odoo scaffold` y usar tal cual | `scaffold` **aún crea** `ir.model.access.csv`: hay que sustituirlo por `ir.access.csv` |

## Cómo usar la IA sin que te dé código antiguo

1. Indica siempre la versión: «en **Odoo 20**...».
2. Antes de pegar el código, revisa esta tabla: si aparece algo de la columna «antiguo», corrígelo.
3. Si al instalar sale un error, busca el mensaje en la tercera columna de estas tablas.
4. Ante la duda, contrasta con la [documentación oficial de Odoo 20](https://www.odoo.com/documentation/20.0/developer.html) o con la [referencia R1-R3](r1_campos_modelos.md).
