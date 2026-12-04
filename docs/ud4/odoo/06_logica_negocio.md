# 6. Lógica de negocio

## 6.1. Objetivo

Los modelos no solo almacenan datos: también pueden incorporar reglas y cálculos propios de la aplicación.

En este apartado aprenderemos a crear campos calculados, campos relacionados, restricciones y métodos de negocio.

## 6.2. Campos calculados

Un campo calculado obtiene su valor mediante un método Python.

Por ejemplo, queremos disponer de un campo que indique si un libro es antiguo, considerando antiguo aquel que se publicó hace más de 50 años. Para simplificar el ejemplo, utilizaremos un umbral fijo que después podremos adaptar.

```python
is_classic = fields.Boolean(
    string='Clásico',
    compute='_compute_is_classic'
)

@api.depends('publication_year')
def _compute_is_classic(self):
    for libro in self:
        libro.is_classic = (
            bool(libro.publication_year)
            and libro.publication_year <= 1976
        )
```

El método asigna el resultado a cada registro del conjunto `self`.

`compute` indica qué método calcula el campo.

## 6.3. El decorador `@api.depends`

El decorador `@api.depends` declara de qué campos depende el cálculo.

```python
@api.depends('publication_year')
```

Cuando cambia el año de publicación, Odoo sabe que debe recalcular el campo dependiente.

Si el cálculo depende de varios campos:

```python
@api.depends('price', 'discount')
def _compute_final_price(self):
    for libro in self:
        libro.final_price = libro.price * (
            1 - libro.discount / 100
        )
```

Debemos declarar todas las dependencias utilizadas por el cálculo.

## 6.4. Campos almacenados

Por defecto, un campo calculado no tiene por qué almacenarse como columna ordinaria en la base de datos.

Si queremos almacenarlo, podemos utilizar `store=True`:

```python
is_classic = fields.Boolean(
    string='Clásico',
    compute='_compute_is_classic',
    store=True
)
```

Al almacenarlo, podemos utilizarlo en búsquedas y agrupaciones del ORM como otros campos almacenados. Debemos declarar correctamente sus dependencias para mantenerlo actualizado.

## 6.5. Campos relacionados: `related`

Un campo relacionado permite acceder a un campo de otro modelo siguiendo una relación.

Por ejemplo, si el libro tiene una categoría, podemos mostrar el nombre de esa categoría:

```python
category_name = fields.Char(
    string='Nombre de categoría',
    related='category_id.name'
)
```

Podemos hacerlo de solo lectura de forma explícita o utilizar `readonly` según las necesidades. Los campos relacionados son de solo lectura por defecto.

También pueden almacenarse con `store=True` cuando resulte conveniente.

## 6.6. Restricciones con `@api.constrains`

Las restricciones permiten validar los datos en el servidor.

Por ejemplo, no queremos aceptar un año de publicación futuro:

```python
from odoo import models, fields, api
from odoo.exceptions import ValidationError


@api.constrains('publication_year')
def _check_publication_year(self):
    for libro in self:
        if libro.publication_year and libro.publication_year > 2026:
            raise ValidationError(
                'El año de publicación no puede ser futuro.'
            )
```

`@api.constrains` indica los campos cuyo cambio debe provocar la comprobación.

`ValidationError` interrumpe la operación y muestra un mensaje al usuario.

En una aplicación real, si la regla depende del año actual, conviene calcularlo dinámicamente en lugar de dejar un año fijo en el código.

## 6.7. Métodos de negocio

Podemos crear métodos que representen acciones propias de la aplicación.

Por ejemplo:

```python
def action_marcar_disponible(self):
    for libro in self:
        libro.write({
            'state': 'available',
            'available': True,
        })
```

Este método podrá invocarse desde otros métodos Python o desde un botón de una vista.

## Actividades

1. Añade un campo calculado que indique si un libro es clásico.
2. Utiliza `@api.depends` para recalcularlo cuando cambie el año.
3. Almacena el campo calculado en la base de datos.
4. Añade un campo relacionado que muestre el nombre de la categoría.
5. Crea una restricción que impida introducir un precio negativo.
6. Crea un método que marque un libro como prestado.

## Preguntas de comprensión

1. ¿Qué función tiene el parámetro `compute`?
2. ¿Para qué sirve `@api.depends`?
3. ¿Qué diferencia existe entre un campo calculado almacenado y uno no almacenado?
4. ¿Qué permite hacer `related`?
5. ¿Qué sucede cuando una restricción lanza una `ValidationError`?

## Resumen

La lógica de negocio permite que los modelos realicen cálculos, mantengan información relacionada y validen los datos. Los decoradores de la API de Odoo ayudan a declarar cuándo deben ejecutarse estos comportamientos.
