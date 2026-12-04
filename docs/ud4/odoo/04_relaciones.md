# 4. Relaciones entre modelos

## 4.1. Objetivo

Una aplicación empresarial no suele trabajar con un único modelo. Los datos se relacionan entre sí: un libro pertenece a una categoría, un autor puede escribir varios libros y un libro puede tener varios autores.

Odoo ofrece tres tipos principales de relaciones:

- `Many2one`
- `One2many`
- `Many2many`

## 4.2. Relación Many2one

Representa una relación en la que muchos registros de un modelo pueden apuntar a un único registro de otro modelo.

Por ejemplo, muchos libros pueden pertenecer a una misma categoría.

Creamos el modelo `biblioteca.categoria`:

```python
from odoo import models, fields


class Categoria(models.Model):
    _name = 'biblioteca.categoria'
    _description = 'Categoría de libros'

    name = fields.Char(string='Nombre', required=True)
```

En el modelo `biblioteca.libro` añadimos:

```python
category_id = fields.Many2one(
    comodel_name='biblioteca.categoria',
    string='Categoría'
)
```

`comodel_name` indica el modelo relacionado. El campo `category_id` almacenará la referencia a una categoría.

## 4.3. Relación One2many

Representa el lado inverso de una relación Many2one: un registro puede estar relacionado con varios registros de otro modelo.

En `biblioteca.categoria` añadimos:

```python
book_ids = fields.One2many(
    comodel_name='biblioteca.libro',
    inverse_name='category_id',
    string='Libros'
)
```

- `comodel_name`: modelo que contiene los registros relacionados.
- `inverse_name`: campo Many2one del otro modelo que apunta a este registro.

**Importante:** un campo One2many necesita un campo Many2one inverso. No funciona como una columna independiente que almacene una lista de identificadores.

## 4.4. Relación Many2many

Permite relacionar varios registros de un modelo con varios registros de otro.

Por ejemplo, un libro puede tener varias etiquetas y una etiqueta puede estar asociada a muchos libros.

Creamos el modelo:

```python
class Etiqueta(models.Model):
    _name = 'biblioteca.etiqueta'
    _description = 'Etiqueta de libros'

    name = fields.Char(string='Nombre', required=True)
```

En `biblioteca.libro` añadimos:

```python
tag_ids = fields.Many2many(
    comodel_name='biblioteca.etiqueta',
    string='Etiquetas'
)
```

Odoo gestiona la tabla intermedia necesaria para almacenar la relación.

## 4.5. Representar relaciones en las vistas

Podemos mostrar la categoría en el formulario del libro:

```xml
<field name="category_id"/>
```

Las relaciones Many2many pueden mostrarse, por ejemplo, mediante etiquetas:

```xml
<field name="tag_ids" widget="many2many_tags"/>
```

Y en el formulario de categoría podemos mostrar sus libros:

```xml
<field name="book_ids">
    <tree>
        <field name="name"/>
        <field name="author"/>
    </tree>
</field>
```

La vista debe estar incluida en el formulario del modelo correspondiente.

## 4.6. Comparación de relaciones

| Tipo | Significado | Ejemplo |
|---|---|---|
| Many2one | Muchos registros apuntan a uno | Muchos libros tienen una categoría. |
| One2many | Un registro se relaciona con muchos | Una categoría contiene libros. |
| Many2many | Muchos con muchos | Libros y etiquetas. |

## Actividades

1. Crea el modelo `biblioteca.categoria`.
2. Relaciona cada libro con una categoría mediante Many2one.
3. Añade el campo inverso One2many en categoría.
4. Crea el modelo `biblioteca.etiqueta`.
5. Relaciona libros y etiquetas mediante Many2many.
6. Muestra las relaciones en los formularios correspondientes.

## Preguntas de comprensión

1. ¿Qué diferencia hay entre Many2one y One2many?
2. ¿Por qué One2many necesita un campo inverso?
3. ¿Qué tipo de relación utilizarías para relacionar alumnos y asignaturas?
4. ¿Qué representa `comodel_name`?
5. ¿Qué función tiene `inverse_name`?

## Resumen

Las relaciones permiten dividir la información en modelos independientes y conectarlos entre sí. Many2one, One2many y Many2many cubren las relaciones más habituales en las aplicaciones empresariales.
