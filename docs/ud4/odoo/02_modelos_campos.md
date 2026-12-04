# 2. Ampliación de modelos y campos

## 2.1. Objetivo

En el apartado anterior creamos el modelo `biblioteca.libro` con tres campos. Ahora vamos a enriquecerlo para almacenar más información y conocer los principales tipos de campos disponibles en Odoo.

Seguiremos trabajando sobre el mismo módulo. No crearemos otro proyecto.

## 2.2. Declarar campos

Los campos se declaran como atributos de la clase del modelo mediante el objeto `fields`.

```python
from odoo import models, fields


class Libro(models.Model):
    _name = 'biblioteca.libro'
    _description = 'Libro de biblioteca'

    name = fields.Char(string='Título', required=True)
    author = fields.Char(string='Autor')
    publication_year = fields.Integer(string='Año de publicación')
    isbn = fields.Char(string='ISBN')
    synopsis = fields.Text(string='Sinopsis')
    price = fields.Float(string='Precio')
    available = fields.Boolean(string='Disponible', default=True)
    publication_date = fields.Date(string='Fecha de publicación')
```

Cada campo tiene un tipo, un nombre técnico y, opcionalmente, parámetros que controlan su comportamiento y presentación.

## 2.3. Tipos de campos habituales

| Tipo | Uso | Ejemplo |
|---|---|---|
| `Char` | Texto corto | Título, ISBN |
| `Text` | Texto largo | Sinopsis |
| `Integer` | Número entero | Número de páginas |
| `Float` | Número decimal | Precio, peso |
| `Boolean` | Verdadero o falso | Disponible |
| `Date` | Fecha sin hora | Fecha de publicación |
| `Datetime` | Fecha y hora | Fecha de registro |
| `Selection` | Valor elegido entre opciones | Estado |
| `Html` | Contenido HTML | Descripción enriquecida |
| `Binary` | Datos binarios | Archivo o imagen |

Ejemplo de `Selection`:

```python
state = fields.Selection(
    selection=[
        ('draft', 'Borrador'),
        ('available', 'Disponible'),
        ('loaned', 'Prestado'),
    ],
    string='Estado',
    default='draft'
)
```

Cada opción se define mediante una pareja: primero el valor técnico almacenado y después la etiqueta que verá el usuario.

## 2.4. Parámetros de los campos

Los campos admiten parámetros que permiten configurar su comportamiento.

| Parámetro | Función |
|---|---|
| `string` | Etiqueta visible del campo. |
| `required` | Hace obligatorio el campo. |
| `readonly` | Impide editarlo desde la interfaz habitual. |
| `default` | Establece un valor predeterminado. |
| `help` | Añade un texto de ayuda. |
| `copy` | Controla si se copia al duplicar un registro. |
| `index` | Solicita un índice en la base de datos para facilitar determinadas búsquedas. |
| `groups` | Limita la visibilidad del campo a determinados grupos. |

Ejemplo:

```python
isbn = fields.Char(
    string='ISBN',
    required=True,
    help='Introduce el ISBN del libro',
    index=True
)
```

`readonly=True` afecta principalmente a la edición desde la interfaz; no debe entenderse como una garantía de inmutabilidad frente a código Python o integraciones.

## 2.5. Valores predeterminados

El parámetro `default` permite asignar un valor inicial:

```python
available = fields.Boolean(
    string='Disponible',
    default=True
)
```

También podemos utilizar una función:

```python
registration_date = fields.Date(
    string='Fecha de registro',
    default=fields.Date.today
)
```

La función se pasa sin paréntesis para que Odoo la ejecute cuando necesite obtener el valor predeterminado.

## 2.6. Actualizar la vista de lista

Para mostrar los nuevos campos debemos modificar la vista XML. Por ejemplo:

```xml
<tree>
    <field name="name"/>
    <field name="author"/>
    <field name="isbn"/>
    <field name="publication_year"/>
    <field name="price"/>
    <field name="available"/>
    <field name="state"/>
</tree>
```

Crear un campo en Python no significa que aparezca automáticamente en todas las vistas. Debemos incorporarlo a cada vista en la que queramos mostrarlo.

## 2.7. Actualizar el módulo

Cuando modificamos el modelo o las vistas:

1. Guardamos los archivos.
2. Reiniciamos Odoo si hemos cambiado código Python.
3. Actualizamos el módulo desde Aplicaciones, o mediante la opción de actualización correspondiente.
4. Comprobamos los cambios.

La actualización del módulo permite a Odoo aplicar los cambios en su registro de modelos y vistas.

## Actividades

1. Añade los campos `synopsis`, `price`, `available` y `state` al modelo.
2. Define tres posibles estados: borrador, disponible y prestado.
3. Establece que los libros nuevos estén inicialmente en estado borrador.
4. Añade a la vista de lista el ISBN, el precio y el estado.
5. Explica la diferencia entre `Char`, `Text` y `Selection`.

## Preguntas de comprensión

1. ¿Dónde se declaran los campos de un modelo?
2. ¿Qué diferencia existe entre `Date` y `Datetime`?
3. ¿Para qué sirve `default`?
4. ¿Qué sucede si declaramos un campo en Python pero no lo añadimos a la vista?
5. ¿Qué diferencia hay entre `required` y `readonly`?

## Resumen

Los modelos de Odoo pueden contener campos de distintos tipos. Sus parámetros permiten establecer etiquetas, valores iniciales, obligatoriedad, ayuda y otras propiedades. Para mostrar los campos en la interfaz debemos incorporarlos a las vistas correspondientes.
