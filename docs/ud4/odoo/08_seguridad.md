# 8. Seguridad y puesta en funcionamiento

## 8.1. Objetivo

Una aplicación empresarial debe controlar quién puede consultar y modificar la información. En este apartado estudiaremos los permisos de acceso, los grupos y las reglas de registro.

## 8.2. Permisos de acceso

Los permisos de acceso se suelen definir en el archivo `security/ir.model.access.csv`.

Su estructura habitual es:

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
```

Cada fila concede permisos a un grupo sobre un modelo.

Ejemplo:

```csv
access_biblioteca_libro_user,biblioteca.libro.user,model_biblioteca_libro,base.group_user,1,1,1,0
```

Los usuarios internos podrán leer, modificar y crear libros, pero no eliminarlos mediante esta regla.

Los cuatro permisos son:

| Permiso | Operación |
|---|---|
| `perm_read` | Leer registros. |
| `perm_write` | Modificar registros. |
| `perm_create` | Crear registros. |
| `perm_unlink` | Eliminar registros. |

Los permisos de acceso se aplican al modelo. No permiten, por sí solos, limitar qué registros concretos puede consultar un usuario.

## 8.3. Crear grupos de usuarios

Podemos definir grupos propios para nuestra aplicación mediante registros de `res.groups`.

Por ejemplo:

```xml
<record id="group_biblioteca_responsable" model="res.groups">
    <field name="name">Responsable de biblioteca</field>
    <field name="category_id" ref="base.module_category_services"/>
</record>
```

Los grupos permiten organizar usuarios y asociarles permisos.

Al crear grupos y reglas, debemos comprobar que los identificadores externos y las categorías utilizadas existen en la versión de Odoo instalada.

## 8.4. Reglas de registro

Las reglas de registro (*record rules*) permiten limitar qué registros puede consultar o modificar un usuario, según el dominio definido.

Ejemplo conceptual:

```xml
<record id="rule_biblioteca_libro" model="ir.rule">
    <field name="name">Libros disponibles</field>
    <field name="model_id" ref="model_biblioteca_libro"/>
    <field name="domain_force">[('available', '=', True)]</field>
    <field name="groups" eval="[(4, ref('base.group_user'))]"/>
</record>
```

Esta regla restringe los registros visibles para los usuarios del grupo indicado a aquellos cuyo campo `available` sea verdadero.

**Importante:** las reglas de registro se combinan con los permisos de acceso. Conceder permiso de lectura sobre un modelo no significa que el usuario pueda leer todos sus registros si existen reglas que los restringen.

Las reglas globales y las asociadas a grupos tienen comportamientos de combinación diferentes. Por eso debemos probar cuidadosamente cualquier configuración de seguridad.

## 8.5. Actualizar e instalar el módulo

Cuando modificamos modelos, vistas o seguridad debemos actualizar el módulo.

Podemos hacerlo desde la interfaz de Odoo, mediante Aplicaciones, o utilizando la línea de comandos.

Ejemplo orientativo:

```bash
python odoo-bin -d nombre_base_datos -u biblioteca
```

Los parámetros indican:

- `-d`: base de datos sobre la que trabajamos.
- `-u`: módulos que queremos actualizar.

La ejecución debe realizarse con la configuración y las rutas de complementos adecuadas para nuestro entorno.

## 8.6. Depuración y registro de errores

Cuando un módulo no se instala o una vista no carga, debemos revisar los registros del servidor.

Podemos utilizar el módulo `logging` de Python:

```python
import logging

_logger = logging.getLogger(__name__)

_logger.info('Se está ejecutando una operación de biblioteca')
_logger.warning('Se ha detectado una situación inesperada')
_logger.error('Se ha producido un error')
```

Niveles habituales:

- `debug`: información detallada para depuración.
- `info`: información general.
- `warning`: situaciones que conviene revisar.
- `error`: errores que requieren atención.
- `exception`: registra un error incluyendo información de la excepción cuando se utiliza dentro de un bloque `except`.

No debemos registrar contraseñas, tokens ni información sensible.

## 8.7. Comprobaciones finales

Antes de dar por terminado un módulo debemos comprobar:

- Que el módulo aparece e instala correctamente.
- Que los modelos se cargan sin errores.
- Que las vistas muestran los campos esperados.
- Que las acciones y los menús funcionan.
- Que las operaciones CRUD se comportan correctamente.
- Que los cálculos y restricciones funcionan.
- Que los usuarios tienen los permisos adecuados.
- Que las reglas de registro no bloquean operaciones legítimas.

## Actividad final

Completa la aplicación Biblioteca con los siguientes requisitos:

1. Los usuarios internos pueden consultar y crear libros.
2. Solo los responsables de biblioteca pueden eliminar libros.
3. Los libros deben disponer de título, ISBN, autor, categoría, precio y estado.
4. Cada libro puede tener varias etiquetas.
5. El formulario debe organizar los datos en pestañas.
6. Debe existir una vista Kanban.
7. Debe incorporarse un botón para cambiar el estado del libro.
8. El sistema debe impedir que se introduzca un precio negativo.
9. Debes probar el módulo con usuarios que tengan distintos permisos.

Entrega:

- El código fuente del módulo.
- Capturas de la aplicación funcionando.
- Una breve explicación de los modelos, relaciones, vistas y permisos implementados.

## Preguntas de comprensión

1. ¿Qué diferencia existe entre permisos de acceso y reglas de registro?
2. ¿Qué operaciones representan los permisos CRUD?
3. ¿Para qué sirven los grupos?
4. ¿Qué función tiene `domain_force`?
5. ¿Cómo podemos actualizar un módulo desde la terminal?
6. ¿Por qué es importante revisar los registros del servidor?

## Resumen

La seguridad permite controlar las operaciones y los registros a los que accede cada usuario. Combinada con una correcta depuración y pruebas, permite entregar módulos más fiables y preparados para su utilización.
