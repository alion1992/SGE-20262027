# 1. Nuestra primera aplicación en Odoo

## 1.1. Objetivo

En esta unidad vamos a desarrollar una aplicación de gestión de biblioteca. Empezaremos con una versión muy sencilla y la ampliaremos progresivamente: primero crearemos un modelo, una vista de lista y un menú; después incorporaremos formularios, relaciones, operaciones del ORM y lógica de negocio.

Al finalizar este apartado tendremos un módulo instalable desde el que podremos registrar libros.

## 1.2. ¿Qué es un módulo?

Un módulo es un conjunto organizado de archivos que añade funcionalidades a Odoo o modifica las existentes. Puede incluir:

- Modelos Python, que representan los datos y su comportamiento.
- Vistas XML, que determinan cómo se muestran los datos.
- Acciones y menús, que permiten acceder a las funcionalidades.
- Ficheros de seguridad, que establecen los permisos.
- Datos iniciales y otros recursos.

## 1.3. Crear la estructura del módulo

Desde el directorio de Odoo ejecutamos:

```bash
python odoo-bin scaffold biblioteca addons
```

![alt text](image.png)

El comando crea el módulo `biblioteca` dentro del directorio `addons`. La estructura generada puede variar ligeramente según la distribución de Odoo, pero encontraremos, entre otros, estos elementos:

![alt text](image-1.png)

No necesitamos utilizar todos los archivos generados. Para esta primera versión nos centraremos en el manifiesto, los modelos, las vistas y los permisos.

## 1.4. El archivo `__manifest__.py`

El manifiesto contiene los metadatos del módulo y declara los archivos que Odoo debe cargar.

Sustituimos su contenido por:

![alt text](image-2.png)

| Clave | Función |
|---|---|
| `name` | Nombre del módulo. |
| `version` | Versión del módulo. |
| `category` | Categoría en la que se clasifica. |
| `summary` | Descripción breve. |
| `author` | Autor del módulo. |
| `depends` | Módulos de los que depende. |
| `data` | Archivos XML y CSV que se cargarán. |
| `installable` | Indica si se puede instalar. |
| `application` | Indica que se presenta como una aplicación. |

**Importante:** los archivos declarados en `data` se cargan en el orden indicado. Por eso debemos declarar los permisos y las vistas en un orden coherente con sus dependencias.

## 1.5. Crear el primer modelo

Los modelos representan los datos que gestiona nuestra aplicación. En Odoo se definen mediante clases Python que heredan de `models.Model`.

En `models/models.py` escribimos:

```python
from odoo import models, fields


class Libro(models.Model):
    _name = 'biblioteca.libro'
    _description = 'Libro de biblioteca'

    name = fields.Char(
        string='Título',
        required=True
    )

    author = fields.Char(
        string='Autor'
    )

    publication_year = fields.Integer(
        string='Año de publicación'
    )
```

- `models.Model`: clase base de los modelos persistentes de Odoo.
- `_name`: nombre técnico del modelo. Se utiliza para identificarlo en Odoo.
- `_description`: descripción legible del modelo.
- `fields.Char()` y `fields.Integer()`: declaran campos de texto y enteros.

Por convención, Odoo transforma el nombre técnico `biblioteca.libro` en el nombre de tabla `biblioteca_libro`. No debemos crear esa tabla manualmente: Odoo gestiona su estructura al instalar o actualizar el módulo.

## 1.6. Registrar el modelo mediante los archivos `__init__.py`

En `models/__init__.py`:

```python
from . import models
```

En el `__init__.py` de la raíz del módulo:

```python
from . import models
```

El archivo de la raíz importa el paquete `models`, y este importa el archivo que contiene nuestra clase. Si omitimos estas importaciones, Odoo no cargará el modelo.

## 1.7. Crear una vista de lista

Las vistas se definen mediante XML. Creamos `views/biblioteca_views.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<odoo>
    <record id="view_biblioteca_libro_tree" model="ir.ui.view">
        <field name="name">biblioteca.libro.tree</field>
        <field name="model">biblioteca.libro</field>
        <field name="arch" type="xml">
            <tree>
                <field name="name"/>
                <field name="author"/>
                <field name="publication_year"/>
            </tree>
        </field>
    </record>
</odoo>
```

Elementos importantes:

- `record`: crea un registro en la base de datos de Odoo.
- `id`: identificador externo del registro dentro del módulo.
- `model="ir.ui.view"`: indica que estamos creando una vista.
- `name`: nombre descriptivo de la vista.
- `model`: modelo cuyos registros se mostrarán.
- `arch`: contiene la definición XML de la interfaz.
- `tree`: define una vista de lista en Odoo 17.
- `field`: indica qué campos se muestran.

## 1.8. Crear una acción y un menú

Añadimos, dentro de la etiqueta `<odoo>` del mismo archivo XML:

```xml
    <record id="action_biblioteca_libro" model="ir.actions.act_window">
        <field name="name">Libros</field>
        <field name="res_model">biblioteca.libro</field>
        <field name="view_mode">tree,form</field>
    </record>

    <menuitem
        id="menu_biblioteca_root"
        name="Biblioteca"
        sequence="10"
    />

    <menuitem
        id="menu_biblioteca_libros"
        name="Libros"
        parent="menu_biblioteca_root"
        action="action_biblioteca_libro"
        sequence="10"
    />
```

Una acción `ir.actions.act_window` indica qué modelo debe abrir Odoo y qué modos de vista puede utilizar.

- `name`: nombre de la acción.
- `res_model`: modelo que se abrirá.
- `view_mode`: modos de vista disponibles.

Los elementos `menuitem` crean las opciones de navegación. El segundo menú es hijo del primero gracias al atributo `parent` y ejecuta la acción indicada en `action`.

## 1.9. Configurar los permisos de acceso

Odoo controla las operaciones que los usuarios pueden realizar sobre cada modelo. Para conceder permisos básicos, editamos `security/ir.model.access.csv`:

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_biblioteca_libro,biblioteca.libro,model_biblioteca_libro,base.group_user,1,1,1,1
```

La fila concede a los usuarios internos (`base.group_user`) permisos para leer, modificar, crear y eliminar registros del modelo.

El identificador `model_biblioteca_libro` se genera a partir del nombre técnico del modelo. En este ejemplo los cuatro permisos están activados con `1`; un `0` significa que ese permiso no se concede mediante esta regla.

## 1.10. Instalar el módulo

Comprobamos que el directorio que contiene `biblioteca` está incluido en `addons_path` en la configuración de Odoo.

Después:

1. Reiniciamos el servidor si hemos añadido o modificado código Python.
2. Activamos el modo desarrollador.
3. Entramos en **Aplicaciones**.
4. Actualizamos la lista de aplicaciones.
5. Buscamos **Biblioteca**.
6. Instalamos el módulo.

Si el módulo no aparece, comprobamos `addons_path`, el manifiesto y que `application` e `installable` estén configurados correctamente.

Si aparece un error, revisamos el registro del servidor: suele indicar el archivo y la línea que debemos corregir.

## 1.11. Comprobación

Al entrar en la aplicación Biblioteca y seleccionar Libros, debemos ver la vista de lista. En esta primera versión todavía no hemos diseñado expresamente un formulario: lo añadiremos en el siguiente apartado.

### Actividades

1. Crea el módulo `biblioteca` siguiendo los pasos del apartado.
2. Cambia el nombre del módulo y el texto de su resumen en el manifiesto.
3. Añade al modelo un campo `isbn` de tipo `Char`.
4. Incluye el campo ISBN en la vista de lista.
5. Actualiza el módulo y comprueba que aparece la nueva columna.

### Preguntas de comprensión

1. ¿Qué función tiene el archivo `__manifest__.py`?
2. ¿Por qué necesitamos los dos archivos `__init__.py`?
3. ¿Qué diferencia hay entre un modelo y una vista?
4. ¿Para qué sirve `ir.actions.act_window`?
5. ¿Qué operaciones permite la regla de acceso que hemos creado?

### Resumen

En este apartado hemos creado un módulo, declarado un modelo Python, registrado sus importaciones, definido una vista de lista, creado una acción y dos menús y configurado los permisos básicos. Ya tenemos una primera aplicación funcional sobre la que seguiremos trabajando.
