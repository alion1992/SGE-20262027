# 3. Vistas de formulario

## 3.1. Objetivo

Hasta ahora consultamos los libros mediante una vista de lista. Para crear y modificar registros de una forma cómoda necesitamos una vista de formulario.

En Odoo, una vista de formulario permite visualizar y editar los campos de un único registro.

## 3.2. Crear una vista de formulario

En `views/biblioteca_views.xml`, añadimos un nuevo registro:

```xml
<record id="view_biblioteca_libro_form" model="ir.ui.view">
    <field name="name">biblioteca.libro.form</field>
    <field name="model">biblioteca.libro</field>
    <field name="arch" type="xml">
        <form string="Libro">
            <sheet>
                <group>
                    <group>
                        <field name="name"/>
                        <field name="author"/>
                        <field name="isbn"/>
                    </group>
                    <group>
                        <field name="publication_year"/>
                        <field name="price"/>
                        <field name="state"/>
                    </group>
                </group>

                <notebook>
                    <page string="Descripción">
                        <field name="synopsis"/>
                    </page>
                </notebook>
            </sheet>
        </form>
    </field>
</record>
```

Elementos principales:

- `form`: define la vista de formulario.
- `sheet`: proporciona el área principal del formulario.
- `group`: organiza los campos en grupos y columnas.
- `notebook`: crea una zona de pestañas.
- `page`: representa una pestaña.
- `field`: muestra un campo del modelo.

## 3.3. Asociar el formulario a la acción

Nuestra acción ya permite los modos `tree,form`. Odoo puede localizar las vistas disponibles para el modelo. Si queremos seleccionar expresamente una vista, podemos asociarla a la acción:

```xml
<record id="action_biblioteca_libro" model="ir.actions.act_window">
    <field name="name">Libros</field>
    <field name="res_model">biblioteca.libro</field>
    <field name="view_mode">tree,form</field>
</record>
```

Con esta configuración, Odoo permite alternar entre la lista y el formulario. Al crear un registro desde la lista, se abrirá el formulario correspondiente.

## 3.4. Organizar formularios

Podemos utilizar varios elementos para estructurar la información:

### Grupos

```xml
<group>
    <field name="name"/>
    <field name="author"/>
</group>
```

Los grupos permiten distribuir los campos en columnas y bloques.

### Pestañas

```xml
<notebook>
    <page string="Datos generales">
        <field name="name"/>
        <field name="author"/>
    </page>
    <page string="Descripción">
        <field name="synopsis"/>
    </page>
</notebook>
```

Las pestañas ayudan a separar la información cuando un formulario contiene muchos campos.

### Separadores y etiquetas

Podemos utilizar `separator` para separar secciones:

```xml
<separator string="Datos de publicación"/>
<group>
    <field name="publication_year"/>
    <field name="publication_date"/>
</group>
```

## 3.5. Widgets

Los widgets permiten modificar la representación visual de un campo sin cambiar su tipo en el modelo.

Por ejemplo, un campo booleano puede mostrarse como una casilla o como un elemento visual alternativo, según el widget utilizado.

```xml
<field name="available" widget="boolean_toggle"/>
```

Los widgets disponibles dependen del tipo de campo y de la versión de Odoo.

## 3.6. Campos invisibles y de solo lectura

En las vistas podemos controlar determinados aspectos de la presentación:

```xml
<field name="isbn" readonly="1"/>
```

En Odoo 17, la visibilidad dinámica puede definirse mediante expresiones:

```xml
<field name="synopsis" invisible="state == 'draft'"/>
```

La expresión se evalúa en el contexto de la vista. Los campos utilizados en expresiones deben estar disponibles en ella, aunque puedan permanecer invisibles.

Estas propiedades de vista controlan la interfaz; no sustituyen las validaciones ni los permisos del servidor.

## Actividades

1. Crea una vista de formulario para los libros.
2. Organiza los campos en dos grupos.
3. Añade dos pestañas: «Datos generales» y «Descripción».
4. Muestra el campo `available` mediante `boolean_toggle`.
5. Comprueba que puedes crear y modificar libros.

## Preguntas de comprensión

1. ¿Qué diferencia hay entre una vista de lista y una de formulario?
2. ¿Para qué sirven `sheet` y `group`?
3. ¿Qué función tiene `notebook`?
4. ¿Qué es un widget?
5. ¿La propiedad `readonly` de una vista sustituye a la seguridad del modelo?

## Resumen

Las vistas de formulario permiten trabajar con un registro individual. Mediante grupos, pestañas, separadores y widgets podemos organizar la información y mejorar la experiencia de usuario.
