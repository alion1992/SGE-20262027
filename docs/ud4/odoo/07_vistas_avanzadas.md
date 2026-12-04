# 7. Vistas avanzadas y personalización

## 7.1. Objetivo

En este apartado ampliaremos la interfaz de Biblioteca y aprenderemos a personalizar modelos y vistas existentes mediante herencia.

## 7.2. Vista Kanban

La vista Kanban permite representar registros como tarjetas organizadas en columnas o agrupaciones.

Añadimos una vista al archivo XML:

```xml
<record id="view_biblioteca_libro_kanban" model="ir.ui.view">
    <field name="name">biblioteca.libro.kanban</field>
    <field name="model">biblioteca.libro</field>
    <field name="arch" type="xml">
        <kanban>
            <field name="name"/>
            <field name="author"/>
            <field name="state"/>

            <templates>
                <t t-name="kanban-box">
                    <div class="oe_kanban_card">
                        <strong>
                            <field name="name"/>
                        </strong>
                        <div>
                            <field name="author"/>
                        </div>
                        <div>
                            <field name="state"/>
                        </div>
                    </div>
                </t>
            </templates>
        </kanban>
    </field>
</record>
```

La plantilla define el contenido de cada tarjeta. Los campos utilizados deben estar declarados en la vista Kanban.

Podemos incluir el modo Kanban en la acción:

```xml
<field name="view_mode">tree,kanban,form</field>
```

## 7.3. Botones en las vistas

Los botones permiten ejecutar métodos de los modelos.

Por ejemplo, añadimos un botón al formulario:

```xml
<header>
    <button
        name="action_marcar_disponible"
        type="object"
        string="Marcar disponible"
    />
</header>
```

- `name`: nombre del método Python que se ejecutará.
- `type="object"`: indica que se invoca un método del modelo.
- `string`: texto visible del botón.

El método debe existir en el modelo y operar sobre `self`, que contendrá los registros correspondientes.

## 7.4. Herencia de modelos

La herencia permite ampliar o modificar modelos existentes sin editar directamente el código original.

Por ejemplo, podemos añadir un campo a un modelo:

```python
class Libro(models.Model):
    _inherit = 'biblioteca.libro'

    editorial = fields.Char(string='Editorial')
```

En este caso no declaramos `_name`, porque queremos ampliar el modelo existente.

También podemos heredar modelos de otros módulos, siempre que declaremos la dependencia correspondiente en el manifiesto.

## 7.5. Herencia de vistas

La herencia de vistas permite insertar, modificar o eliminar elementos de una vista existente.

Ejemplo:

```xml
<record id="view_biblioteca_libro_form_inherit"
        model="ir.ui.view">

    <field name="name">biblioteca.libro.form.inherit</field>
    <field name="model">biblioteca.libro</field>
    <field name="inherit_id" ref="biblioteca.view_biblioteca_libro_form"/>

    <field name="arch" type="xml">
        <xpath expr="//field[@name='author']" position="after">
            <field name="editorial"/>
        </xpath>
    </field>
</record>
```

`inherit_id` identifica la vista que queremos ampliar.

`xpath` localiza un elemento de la vista original y `position` indica dónde aplicar el cambio.

Posiciones habituales:

- `inside`: dentro del elemento localizado.
- `before`: antes del elemento.
- `after`: después del elemento.
- `replace`: sustituye el elemento.
- `attributes`: modifica sus atributos.

## 7.6. Heredar una vista de otro módulo

También podemos modificar vistas pertenecientes a otros módulos de Odoo.

Para hacerlo:

1. Declaramos el módulo original en `depends`.
2. Localizamos el identificador externo de la vista.
3. Creamos una vista heredada con `inherit_id`.
4. Aplicamos los cambios mediante XPath.

Debemos evitar modificar directamente los archivos originales de Odoo, ya que las actualizaciones podrían sobrescribir nuestros cambios.

## Actividades

1. Crea una vista Kanban para los libros.
2. Incorpora un botón que marque un libro como disponible.
3. Añade el campo editorial mediante herencia de modelo.
4. Incorpora el campo editorial en el formulario mediante XPath.
5. Modifica la acción para permitir acceder a la vista Kanban.

## Preguntas de comprensión

1. ¿Qué diferencia existe entre una vista de lista y una Kanban?
2. ¿Qué hace un botón con `type="object"`?
3. ¿Para qué sirve `_inherit`?
4. ¿Qué función tiene `inherit_id`?
5. ¿Qué permite hacer XPath?

## Resumen

Las vistas avanzadas mejoran la presentación de los datos y los botones permiten ejecutar acciones. La herencia de modelos y vistas facilita ampliar funcionalidades sin modificar directamente los módulos originales.
