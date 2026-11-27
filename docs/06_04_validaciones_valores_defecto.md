---
title: Validaciones y valores por defecto
description: Excepciones, restricciones (@api.constrains y models.Constraint), valores por defecto y mensajes de log en Odoo 20
---

# Validaciones y Valores por Defecto

Seguimos con el módulo `tasks_sergio`, ya organizado en **un fichero por modelo** (apartado anterior). En este apartado vamos a hacer que nuestros datos sean más **fiables** y más **cómodos de introducir**:

- **Validaciones**: impedir que se guarden datos incorrectos (una tarea que termina antes de empezar, un sprint repetido...)
- **Valores por defecto**: que los formularios aparezcan ya rellenos con valores razonables
- **Mensajes de log**: dejar constancia de lo que pasa para poder depurar

!!! note "Consulta rápida"
    Tienes un resumen de restricciones y valores por defecto en la chuleta [R1. Campos y modelos](r1_campos_modelos.md).

## Excepciones en Odoo

Cuando algo no es correcto, el código **lanza una excepción**. Odoo tiene sus propias excepciones en `odoo.exceptions`, y cuando se lanza una de ellas:

- **Deshace** todos los cambios de la operación en la base de datos (*rollback*): no se guarda nada a medias
- Muestra al usuario una **ventana con el mensaje** que hayamos escrito, en lugar de un error técnico

| Excepción | Cuándo usarla | Ejemplo |
|---|---|---|
| **`ValidationError`** | Los **datos** no cumplen una regla de negocio. Es la que usaremos con `@api.constrains` | "La fecha de fin no puede ser anterior a la de inicio" |
| **`UserError`** | El usuario intenta una **acción** que no tiene sentido. La usaremos en los botones | "No puedes cancelar un pedido ya servido" |
| **`AccessError`** | Lo lanza Odoo cuando el usuario **no tiene permiso** | Un usuario sin permisos intenta borrar un registro |
| **`MissingError`** | Lo lanza Odoo cuando el registro **ya no existe** | Abrir una tarea que otro usuario acaba de borrar |

Para usarlas, se importan al principio del fichero:

```python
from odoo.exceptions import ValidationError
```

!!! warning "La excepción `Warning` ya no existe"
    En apuntes y ejemplos antiguos verás `from odoo.exceptions import Warning`. En Odoo 20 **no existe** y el módulo no cargará. Usa `UserError` o `ValidationError`.

!!! tip "Los errores de programación no se capturan"
    Las excepciones de Odoo son para **avisar al usuario** de que sus datos o sus acciones no son correctos. Si el fallo es del código (un campo mal escrito, una variable vacía...), **no lo escondas** con un `try/except` convirtiéndolo en un mensaje al usuario: lee el error en el log y **arregla el código**.

## Validaciones con `@api.constrains`

El decorador `@api.constrains` marca un método que Odoo ejecuta **automáticamente al guardar**, cada vez que se crean o modifican los campos indicados. Si el método lanza un `ValidationError`, el registro **no se guarda** y el usuario ve el mensaje.

### Ejemplo 1: Fechas de la Tarea

Una tarea no puede terminar antes de empezar. En `models/task.py`:

```python
from odoo import api, fields, models
from odoo.exceptions import ValidationError

...

    @api.constrains('start_date', 'end_date')
    def _check_dates(self):
        for task in self:
            if task.end_date and task.end_date < task.start_date:
                raise ValidationError(
                    "La fecha de fin de la tarea no puede ser anterior a la de inicio.")
```

**Explicación**:

- `@api.constrains('start_date', 'end_date')`: el método se ejecuta al guardar si se ha creado la tarea o se ha cambiado alguna de las dos fechas
- `for task in self`: como en los computados, `self` puede tener varios registros
- `if task.end_date and ...`: la fecha de fin no es obligatoria; si está vacía no hay nada que comprobar
- `raise ValidationError(...)`: cancela el guardado y muestra el mensaje
- Por convención, estos métodos se llaman `_check_<lo que comprueban>`

!!! note "¿Y las fechas del sprint?"
    En el sprint no hace falta esta validación: desde el apartado anterior, la fecha de fin **se calcula** a partir de la de inicio y la duración, así que nunca puede ser anterior.

### Ejemplo 2: Duración del Sprint

Lo que sí hay que controlar en el sprint es la **duración**. En `models/sprint.py`, la cabecera queda así (**conserva** el `import` de `timedelta` del 6.3, lo sigue usando `_compute_end_date`):

```python
from datetime import timedelta

from odoo import api, fields, models
from odoo.exceptions import ValidationError

...

    @api.constrains('duration')
    def _check_duration(self):
        for sprint in self:
            if sprint.duration < 1 or sprint.duration > 30:
                raise ValidationError(
                    "La duración del sprint debe estar entre 1 y 30 días.")
```

Como solo hemos añadido métodos (no campos nuevos), con `--dev=all` basta con recargar la página. Si no se aplica, **actualiza el módulo**.

### Verificación

1. Crea una tarea con fecha de fin anterior a la de inicio: debe aparecer el mensaje y no guardarse
2. Crea un sprint con duración 40: debe aparecer el mensaje
3. Corrige el dato y comprueba que ya se guarda

!!! danger "📸 CAPTURA PENDIENTE DE REHACER (Odoo 20)"
    `15_EjemploExcpecionValidacion.png`: formulario de una tarea con la fecha de fin anterior a la de inicio y la ventana de error «La fecha de fin de la tarea no puede ser anterior a la de inicio».

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/16_EjemploExcpecionValidacion.png){ width="75%" }
  <figcaption>Mensaje de error de validación</figcaption>
</figure>

!!! warning "Solo se comprueba al guardar esos campos"
    `@api.constrains` solo se ejecuta al **crear** el registro o al **modificar** alguno de los campos del decorador. Los registros que ya tenías guardados **no se revisan** al actualizar el módulo: por ejemplo, un sprint antiguo con duración 0 no dará error hasta que alguien cambie su duración.

    Además, solo admite campos del propio modelo: `@api.constrains('sprint_id.name')` **no** funciona.

## Restricciones en la Base de Datos: `models.Constraint`

Algunas reglas sencillas las puede comprobar directamente **PostgreSQL**, sin escribir ningún método. La más habitual es que un valor **no se repita**: por ejemplo, que no haya dos sprints con el mismo nombre.

En `models/sprint.py`, dentro de la clase y justo después de `_description`:

```python
class Sprint(models.Model):
    _name = 'tasks_sergio.sprint'
    _description = 'Sprint de un proyecto'

    _name_unique = models.Constraint(
        'UNIQUE(name)',
        "Ya existe un sprint con ese nombre.")
```

**Explicación**:

- `_name_unique`: nombre de la restricción (empieza por guion bajo). Odoo crea en PostgreSQL un índice llamado `tasks_sergio_sprint_name_unique`
- `'UNIQUE(name)'`: la regla en SQL: el campo `name` no se puede repetir
- El segundo parámetro es el mensaje que verá el usuario

También se pueden usar reglas `CHECK`, por ejemplo `models.Constraint('CHECK(duration > 0)', "...")`.

Como la restricción se crea en la base de datos, hay que **actualizar el módulo**.

!!! warning "Si ya hay datos repetidos, la restricción no se crea"
    Si al actualizar ya existen dos sprints con el mismo nombre, PostgreSQL no puede crear la restricción. **El módulo se actualiza sin mostrar ningún error en pantalla**, pero en el log aparece:

    ```
    ERROR ... odoo.schema: Constraint not added: could not create unique index "tasks_sergio_sprint_name_unique"
    ```

    y la restricción **no existe**. Solución: cambia el nombre de los sprints repetidos y **vuelve a actualizar** el módulo.

!!! danger "`_sql_constraints` ya no funciona"
    En apuntes y ejemplos de versiones anteriores verás:

    ```python
    _sql_constraints = [('name_uniq', 'unique(name)', 'Ya existe...')]
    ```

    En Odoo 20 esta forma **se ignora**: solo aparece un aviso en el log y la restricción no se crea. Usa siempre `models.Constraint`.

| | `@api.constrains` | `models.Constraint` |
|---|---|---|
| Dónde se comprueba | En Python, al guardar | En PostgreSQL |
| Qué puede comprobar | Cualquier regla | Reglas simples: `UNIQUE`, `CHECK` |
| Ideal para | Reglas de negocio (fechas, rangos, relaciones) | Valores que no se pueden repetir |

## Valores por Defecto

Un **valor por defecto** es el valor con el que aparece un campo cuando se **crea** un registro nuevo. Se indica con el parámetro `default`.

- Se asigna **una sola vez**, al crear el registro
- El usuario **puede cambiarlo**
- Ahorra trabajo y evita errores al introducir datos

| | Valor por defecto | Campo computado |
|---|---|---|
| **Cuándo se calcula** | Solo al crear | Cuando cambian sus dependencias |
| **¿El usuario puede cambiarlo?** | Sí | No |
| **Parámetro** | `default=` | `compute=` |
| **¿Se guarda en BD?** | Sí, como cualquier campo | Solo con `store=True` |

Hay cuatro formas de indicar un valor por defecto. Las vemos de más sencilla a más completa.

### 1. Un Valor Fijo

En `models/sprint.py`, los sprints durarán 14 días salvo que se indique otra cosa:

```python
duration = fields.Integer(
    string="Duración (días)",
    default=14,
    help="Número de días que dura el sprint")
```

Y en `models/task.py`, las tareas serán de prioridad media:

```python
priority = fields.Selection(
    selection=[
        ('low', 'Baja'),
        ('medium', 'Media'),
        ('high', 'Alta'),
    ],
    string="Prioridad",
    default='medium',
    help="Prioridad de la tarea")
```

!!! warning "El tipo del valor debe coincidir con el del campo"
    - `Integer` / `Float`: un número (`default=14`, no `default="14"`)
    - `Boolean`: `True` o `False`
    - `Selection`: el **valor** de la opción (`'medium'`), no la etiqueta (`'Media'`)

### 2. Una Función (sin Paréntesis)

Para que la fecha de inicio de una tarea nueva sea **el momento actual**:

```python
start_date = fields.Datetime(
    string="Fecha de inicio",
    required=True,
    default=fields.Datetime.now,
    help="Fecha y hora de inicio de la tarea")
```

Fíjate en que ponemos `fields.Datetime.now` **sin paréntesis**: le pasamos a Odoo la **función**, y Odoo la ejecuta cada vez que se crea una tarea.

!!! danger "Error típico: poner paréntesis"
    ```python
    # MAL: se ejecuta UNA sola vez, al arrancar Odoo
    start_date = fields.Datetime(default=fields.Datetime.now())

    # BIEN: Odoo la ejecuta cada vez que se crea un registro
    start_date = fields.Datetime(default=fields.Datetime.now)
    ```

    Con paréntesis, todas las tareas tendrían la fecha y hora en que se arrancó el servidor. Además, el error no se nota en clase (arrancas Odoo y pruebas enseguida): aparece días después.

!!! tip "Para campos `Date` (sin hora)"
    Usa `default=fields.Date.context_today`: devuelve el día de hoy según la zona horaria del usuario.

### 3. Una Función `lambda`

Cuando el valor depende del **entorno** (por ejemplo, del usuario que está conectado), usamos una función `lambda`: una función de una sola línea que recibe `self`.

Vamos a añadir a las tareas un **responsable**, que por defecto será el usuario que la crea. En `models/task.py`:

```python
user_id = fields.Many2one(
    'res.users',
    string="Responsable",
    default=lambda self: self.env.user,
    help="Persona responsable de la tarea")
```

**Explicación**:

- `'res.users'`: el modelo de **usuarios** de Odoo. Podemos relacionarnos con modelos de Odoo igual que con los nuestros
- `self.env`: el **entorno** de Odoo: da acceso al usuario conectado, a la base de datos y a todos los modelos
- `self.env.user`: el usuario conectado
- A diferencia del creador del registro (`create_uid`, que Odoo ya guarda solo), el responsable **se puede cambiar**

Añade `user_id` al formulario de tareas (`views/task_views.xml`) y **actualiza el módulo** (campo nuevo).

### 4. Una Función con Búsqueda

La forma más completa: un método del modelo que **busca** el valor. Queremos que una tarea nueva se asigne automáticamente al **sprint en curso** (el que ha empezado y todavía no ha terminado).

En `models/task.py`, el método debe ir **antes** del campo que lo usa:

```python
    def _default_sprint(self):
        sprint = self.env['tasks_sergio.sprint'].search(
            [('start_date', '<=', fields.Datetime.now()),
             ('end_date', '>=', fields.Datetime.now())],
            order='start_date', limit=1)
        return sprint

    sprint_id = fields.Many2one(
        'tasks_sergio.sprint',
        string="Sprint",
        ondelete='set null',
        default=_default_sprint,
        help="Sprint al que pertenece esta tarea")
```

**Explicación**:

- `self.env['tasks_sergio.sprint']`: accedemos al modelo de sprints desde el de tareas
- `.search([...])`: busca registros que cumplan las condiciones. Cada condición es una tupla `(campo, operador, valor)`, y todas deben cumplirse
- `order='start_date', limit=1`: si hay varios, nos quedamos con el que empezó antes
- Si no encuentra ninguno, devuelve un conjunto vacío y la tarea queda **sin sprint**
- `default=_default_sprint`: **sin comillas** y **sin paréntesis** (al revés que `compute`, que va entre comillas)

!!! tip "Las condiciones de búsqueda (dominios)"
    Esta lista de tuplas se llama **dominio** y la usaremos mucho (filtros, búsquedas, acciones). Tienes los operadores disponibles en la chuleta [R3. Dominios, contexto y ORM rápido](r3_dominios_contexto_orm.md).

### Verificación

1. Crea un sprint que haya empezado hace unos días (duración 14)
2. Crea una tarea nueva **sin tocar nada**: la fecha de inicio es ahora, la prioridad es media, el responsable eres tú y el sprint es el que está en curso
3. Cambia esos valores: debe dejarte
4. Crea un sprint nuevo: la duración aparece con 14

!!! danger "📸 CAPTURA PENDIENTE DE REHACER (Odoo 20)"
    `18_EjemploValoresDefecto.png`: formulario de una tarea nueva, sin tocar, con la fecha de inicio, la prioridad Media, el Responsable y el Sprint ya rellenos.

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/17_EjemploValoresDefecto.png){ width="75%" }
  <figcaption>Campos con valores por defecto pre-rellenados</figcaption>
</figure>

## Mensajes de Log

El **log** es el registro de lo que va haciendo el servidor. Además de los errores, nosotros también podemos escribir mensajes en él para saber qué está pasando. Odoo usa el módulo estándar de Python `logging`.

### Configurar el Logger

Al principio de `models/task.py`, después de los imports:

```python
import logging

from odoo import api, fields, models
from odoo.exceptions import ValidationError

_logger = logging.getLogger(__name__)
```

- `logging.getLogger(__name__)`: crea un *logger* con el nombre del fichero actual. En el log aparecerá como `odoo.addons.tasks_sergio.models.task`, así que sabremos exactamente **de qué fichero** viene cada mensaje (otra ventaja de tener un fichero por modelo)
- `_logger`: la variable que usaremos en todo el fichero

### Niveles de Log

| Nivel | Uso | ¿Se ve por defecto? |
|---|---|---|
| `_logger.debug()` | Detalles para depurar | No |
| `_logger.info()` | Eventos normales importantes | Sí |
| `_logger.warning()` | Situaciones anormales, pero no graves | Sí |
| `_logger.error()` | Una operación ha fallado | Sí |

### Usar el Logger

Vamos a avisar en el log cuando se crea una tarea y **no hay ningún sprint en curso**. Completamos `_default_sprint`:

```python
    def _default_sprint(self):
        sprint = self.env['tasks_sergio.sprint'].search(
            [('start_date', '<=', fields.Datetime.now()),
             ('end_date', '>=', fields.Datetime.now())],
            order='start_date', limit=1)
        if not sprint:
            _logger.warning("No hay ningún sprint en curso: la tarea se crea sin sprint")
        return sprint
```

### Ver los Logs

```bash
docker logs -f odoo_sergio
```

Para ver solo los mensajes de nuestro módulo:

```bash
docker logs -f odoo_sergio 2>&1 | grep tasks_sergio
```

(`Ctrl + C` para salir.) Crea una tarea nueva cuando no haya ningún sprint en curso y verás:

<figure markdown="span" align="center">
  ![Image title](./imgs/ejemploT/18_salida_log_warning.png){ width="95%" }
  <figcaption>Salida de log con el Warning provocado en el código</figcaption>
</figure>


!!! note "¿Por qué `2>&1`?"
    Odoo escribe el log por la **salida de errores**, y `grep` solo lee la salida normal. `2>&1` junta las dos para que `grep` pueda filtrarlo todo.

??? tip "Ampliación: ver también los mensajes `debug`"
    Por defecto no se muestran los mensajes `debug`. Para verlos, añade en `data/odoo_config/odoo.conf`:

    ```ini
    log_level = debug
    ```

    y reinicia el contenedor (`docker compose restart`). Ojo: el log se llenará de mensajes internos de Odoo. Cuando termines, quita la línea y vuelve a reiniciar.

    Si encadenas varios `grep`, añade `--line-buffered` a todos menos al último para que los mensajes salgan al momento:

    ```bash
    docker logs -f odoo_sergio 2>&1 | grep --line-buffered tasks_sergio | grep WARNING
    ```

!!! tip "Buenas prácticas"

    1. **Mensajes claros para el usuario**: que digan qué está mal y, si se puede, cómo arreglarlo. Mejor "La duración del sprint debe estar entre 1 y 30 días" que "Error en los datos"
    2. **Usa la excepción adecuada**: `ValidationError` para datos incorrectos, `UserError` para acciones que no tienen sentido. Nunca `raise Exception(...)`
    3. **Unicidad con `models.Constraint`**, no buscando duplicados a mano
    4. **Valores por defecto con funciones sin paréntesis** (`fields.Datetime.now`, `fields.Date.context_today`)
    5. **No escribas datos sensibles en el log** (contraseñas, datos personales)

??? note "Código completo de la sesión"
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

        def _default_sprint(self):
            sprint = self.env['tasks_sergio.sprint'].search(
                [('start_date', '<=', fields.Datetime.now()),
                 ('end_date', '>=', fields.Datetime.now())],
                order='start_date', limit=1)
            if not sprint:
                _logger.warning("No hay ningún sprint en curso: la tarea se crea sin sprint")
            return sprint

        sprint_id = fields.Many2one(
            'tasks_sergio.sprint',
            string="Sprint",
            ondelete='set null',
            default=_default_sprint,
            help="Sprint al que pertenece esta tarea")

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
                <field name="sprint_id"/>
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

---

## 🧩 Tu Turno: Gestor de Cocina

Ahora vas a añadir validaciones, valores por defecto y mensajes de log al proyecto de cocina. Recuerda que, desde el apartado anterior, cada modelo tiene su fichero: trabaja en `models/dish.py` y `models/menu.py`.

### Objetivos y Contexto

- **Validaciones** para que no se puedan guardar platos ni menús con datos incorrectos
- **Valores por defecto** para que crear platos y menús sea más rápido
- Un **mensaje de log** que avise de un problema de configuración

### Pasos a Realizar

1. **Importar lo necesario**

    En `models/dish.py` y `models/menu.py`, importa `ValidationError`. En `models/dish.py` configura además el logger (`import logging` y `_logger = logging.getLogger(__name__)`).

2. **Validar el precio del plato**

    Con `@api.constrains('price')`: el precio debe ser **mayor que cero**.

3. **Validar el tiempo de preparación**

    Si se ha indicado (no es 0), debe estar **entre 1 y 240 minutos**.

    Pista: `if dish.preparation_time and not 1 <= dish.preparation_time <= 240:`

4. **Validar el descuento**

    El descuento que añadiste en el apartado anterior debe estar **entre 0 y 100**.

5. **Validar las fechas del menú**

    Si hay fecha de fin, no puede ser anterior a la fecha de inicio.

6. **Un menú activo debe tener platos**

    Con `@api.constrains('is_active', 'dish_ids')`: si el menú está activo y no tiene ningún plato, lanza un `ValidationError`.

    Pista: un Many2many vacío es falso: `if menu.is_active and not menu.dish_ids:`

7. **Nombre de plato único**

    Con `models.Constraint`, impide que haya dos platos con el mismo nombre. Si ya tienes platos repetidos, cámbiales el nombre antes de actualizar (y revisa el log).

8. **Categoría por defecto «Sin clasificar»**

    - Crea desde Odoo la categoría **Sin clasificar**
    - En el modelo Plato, crea un método `_default_category` que busque la categoría con ese nombre (`limit=1`) y úsalo como `default` de `category_id`
    - Si no la encuentra, escribe en el log un `_logger.warning` que lo indique

    Pista: el dominio es `[('name', '=', 'Sin clasificar')]`

9. **Fecha de inicio del menú: hoy**

    Usa `default=fields.Date.context_today` (sin paréntesis).

10. **Responsable del menú**

    Añade al Menú un campo `user_id` (Many2one a `res.users`, «Responsable») que por defecto sea el usuario conectado.

11. **Actualizar las vistas**

    Añade `user_id` al formulario de Menú. Actualiza el módulo.

### Verificaciones y Resultado Esperado

Intenta guardar cada uno de estos datos: **todos deben fallar** con un mensaje claro.

| Prueba | Mensaje esperado (más o menos) |
|---|---|
| Plato con precio -5 € | El precio del plato debe ser mayor que cero |
| Plato con 300 minutos de preparación | El tiempo de preparación debe estar entre 1 y 240 minutos |
| Plato con un 150 % de descuento | El descuento debe estar entre 0 y 100 |
| Dos platos llamados «Pizza Margarita» | Ya existe un plato con ese nombre |
| Menú que termina antes de empezar | La fecha de fin del menú no puede ser anterior a la de inicio |
| Menú activo sin platos | Un menú activo debe tener al menos un plato |
| Quitar todos los platos de un menú activo | Un menú activo debe tener al menos un plato |

Y comprueba que:

- Un plato nuevo aparece con la categoría **Sin clasificar** y marcado como disponible
- Si borras (o renombras) la categoría Sin clasificar y creas un plato, aparece el aviso en el log
- Un menú nuevo aparece con la fecha de hoy y contigo como responsable
- Puedes cambiar todos estos valores

!!!question "Preguntas para Reflexionar"

    1. ¿Por qué la unicidad del nombre se hace con `models.Constraint` y el rango del descuento con `@api.constrains`? ¿Se podría hacer el descuento con un `CHECK`?
    2. Si un plato ya guardado tiene un descuento de 150 % (de antes de añadir la validación), ¿cuándo dará error?
    3. ¿Qué pasaría si escribieras `default=fields.Date.context_today()` con paréntesis?
    4. ¿Qué diferencia hay entre el campo `user_id` (Responsable) y el campo `create_uid` que Odoo añade solo?

## Enlaces de interés

- [Documentación oficial: Constraints (`@api.constrains` y `models.Constraint`) en la referencia del ORM (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#constraints-and-indexes)
- [Documentación oficial: Excepciones en la referencia del ORM (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/reference/backend/orm.html#module-odoo.exceptions)
- [Documentación oficial: Server framework 101 - Constraints (Odoo 20)](https://www.odoo.com/documentation/20.0/developer/tutorials/server_framework_101/10_constraints.html)
- [Documentación de Python: logging](https://docs.python.org/3/library/logging.html)
