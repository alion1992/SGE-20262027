# 5. ORM y operaciones CRUD

## 5.1. Objetivo

Odoo utiliza un ORM (*Object Relational Mapping*) para trabajar con los datos de la base de datos mediante objetos y modelos Python.

En lugar de escribir SQL para cada operación, utilizamos métodos y campos del ORM. Odoo se encarga de traducir esas operaciones a las consultas necesarias y de aplicar sus mecanismos internos.

CRUD representa las cuatro operaciones básicas sobre los datos:

- Create: crear.
- Read: consultar.
- Update: modificar.
- Delete: eliminar.

## 5.2. El entorno `self.env`

Desde los métodos de un modelo podemos acceder al entorno de Odoo mediante `self.env`.

Por ejemplo:

```python
self.env['biblioteca.libro']
```

Devuelve un conjunto de registros del modelo indicado, inicialmente sin filtrar.

También podemos acceder al usuario actual y a la compañía, entre otros elementos:

```python
self.env.user
self.env.company
```

## 5.3. Crear registros: `create()`

El método `create()` permite crear registros.

```python
libro = self.env['biblioteca.libro'].create({
    'name': 'El nombre de la rosa',
    'author': 'Umberto Eco',
    'publication_year': 1980,
})
```

El método recibe un diccionario con los valores de los campos y devuelve el registro creado.

## 5.4. Consultar registros: `search()`

`search()` permite localizar registros utilizando un dominio.

```python
libros = self.env['biblioteca.libro'].search([])
```

Un dominio es una estructura que expresa condiciones de búsqueda.

Ejemplo: libros publicados después del año 2000.

```python
libros = self.env['biblioteca.libro'].search([
    ('publication_year', '>', 2000)
])
```

Un dominio está formado por condiciones que incluyen:

1. Nombre del campo.
2. Operador.
3. Valor de comparación.

Algunos operadores habituales son `=`, `!=`, `>`, `>=`, `<`, `<=`, `like`, `ilike`, `in` y `not in`.

## 5.5. Acceder a registros: `browse()`

`browse()` permite obtener un conjunto de registros a partir de sus identificadores:

```python
libro = self.env['biblioteca.libro'].browse(5)
```

No debe confundirse con `search()`: `browse()` construye el conjunto de registros a partir de los identificadores indicados; no realiza una búsqueda por condiciones de negocio.

## 5.6. Modificar registros: `write()`

`write()` permite modificar uno o varios registros:

```python
libro.write({
    'state': 'available',
    'available': True,
})
```

Si `libro` contiene varios registros, la modificación se aplica a todos ellos.

También podemos utilizarlo desde un método del propio modelo:

```python
def action_marcar_disponible(self):
    self.write({
        'state': 'available',
        'available': True,
    })
```

## 5.7. Eliminar registros: `unlink()`

`unlink()` elimina los registros del conjunto:

```python
libro.unlink()
```

Es una operación destructiva. En una aplicación real debemos valorar las reglas de negocio y los permisos antes de permitir eliminaciones.

## 5.8. Trabajar con conjuntos de registros

El ORM trabaja con conjuntos de registros, conocidos como *recordsets*. Un recordset puede contener cero, uno o varios registros.

Podemos recorrerlo:

```python
for libro in libros:
    print(libro.name)
```

También existen métodos útiles:

```python
libros_disponibles = libros.filtered(
    lambda libro: libro.available
)
```

`filtered()` devuelve los registros que cumplen la condición indicada.

```python
titulos = libros.mapped('name')
```

`mapped()` obtiene los valores de un campo o aplica una función sobre los registros.

## 5.9. Ejemplo de método en el modelo

Podemos incorporar un método que marque como prestados todos los libros seleccionados:

```python
def action_marcar_prestado(self):
    self.write({
        'state': 'loaned',
        'available': False,
    })
```

Más adelante lo conectaremos a un botón de la vista.

## Actividades

1. Crea un método que busque todos los libros publicados antes del año 2000.
2. Crea un método que marque un libro como disponible mediante `write()`.
3. Busca los libros cuyo título contenga una palabra determinada utilizando `ilike`.
4. Utiliza `filtered()` para obtener los libros disponibles.
5. Utiliza `mapped()` para obtener una lista con los títulos.

## Preguntas de comprensión

1. ¿Qué significa ORM?
2. ¿Qué devuelve `create()`?
3. ¿Qué es un dominio?
4. ¿Qué diferencia existe entre `search()` y `browse()`?
5. ¿Qué ocurre cuando ejecutamos `write()` sobre un recordset con varios registros?
6. ¿Qué diferencia hay entre `unlink()` y `write()`?

## Resumen

El ORM permite trabajar con los datos de Odoo desde Python. Mediante recordsets y métodos como `create`, `search`, `browse`, `write` y `unlink` podemos realizar las operaciones CRUD sin gestionar manualmente las consultas SQL.
