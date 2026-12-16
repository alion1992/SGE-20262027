# Ejercicios: Validaciones y campos calculados en Odoo

En estos ejercicios continuaremos trabajando con el módulo de gestión de
entradas. Partiremos del formulario de **Entradas** y ampliaremos su
funcionalidad mediante restricciones, campos calculados y campos de solo
lectura.

## Ejercicio 1. Validación de la ubicación de las butacas

**Objetivo:** Implementar restricciones mediante `@api.constrains` para
garantizar que los datos introducidos en la ubicación de una entrada
sean correctos.

En el modelo `Entradas`, añade las siguientes restricciones:

-   **Butaca:** el número de butaca debe estar comprendido entre 1 y 20,
    ambos incluidos.
-   **Fila:** el número de fila debe estar comprendido entre 0 y 10,
    ambos incluidos.
-   **Sección:** el número de sección debe estar comprendido entre 1 y
    4, ambos incluidos.

Si el usuario introduce un valor fuera de los límites establecidos, Odoo
deberá impedir guardar el registro y mostrar un mensaje de error que
indique qué dato es incorrecto.

### Ejemplos de comprobación

  Campo       Valor Resultado
  --------- ------- -----------
  Butaca         10 Correcto
  Butaca         25 Error
  Fila            0 Correcto
  Fila           12 Error
  Sección         4 Correcto
  Sección         5 Error

## Ejercicio 2. Butacas reservadas para la alcaldía

**Objetivo:** Implementar una restricción que compruebe varios campos
simultáneamente mediante `@api.constrains`.

En el teatro existen unas butacas reservadas exclusivamente para la
alcaldía. Debes implementar la siguiente condición:

-   La entrada corresponde a la **sección 4**.
-   La fila seleccionada es la **fila 5 o la fila 6**.
-   La butaca seleccionada es la **butaca 16 o la butaca 17**.

Cuando se cumplan simultáneamente estas condiciones, Odoo deberá impedir
guardar la entrada y mostrar el siguiente mensaje:

> Esta butaca está reservada para el alcalde o alcaldesa y su
> acompañante. Por favor, seleccione otra ubicación.

### Ejemplos de comprobación

    Sección   Fila   Butaca Resultado
  --------- ------ -------- -----------
          4      5       16 Error
          4      5       17 Error
          4      6       16 Error
          4      6       17 Error
          4      5       15 Correcto
          4      4       16 Correcto
          3      5       16 Correcto

## Ejercicio 3. Número de referencia de la entrada

**Objetivo:** Crear un campo calculado que genere automáticamente una
referencia identificativa para cada entrada.

Añade al modelo `Entradas` un nuevo campo llamado **Número de
referencia**, que será de solo lectura.

La referencia estará formada por la concatenación de los siguientes
elementos, en este orden:

1.  Número de fila.
2.  Número de sección.
3.  Número de butaca.
4.  La palabra `Concierto`.

Por tanto, el formato será:

`Fila + Sección + Butaca + Concierto`

### Ejemplos

    Fila   Sección   Butaca Número de referencia
  ------ --------- -------- ----------------------
       2         1        5 `215Concierto`
       5         4       16 `5416Concierto`
       8         2       10 `8210Concierto`

**Requisitos:**

-   El campo debe actualizarse automáticamente cuando cambie la fila, la
    sección o la butaca.
-   El usuario no podrá modificar manualmente el número de referencia.
-   Utiliza un campo calculado y las dependencias necesarias para
    mantenerlo actualizado.

## Ejercicio 4. Cálculo del precio, IVA y precio total

**Objetivo:** Ampliar el formulario de entradas para calcular y mostrar
el desglose económico de cada entrada.

Añade los siguientes campos al modelo `Entradas`:

-   **Precio total:** campo que podrá introducir o modificar el usuario.
-   **Precio sin IVA:** mostrará el importe correspondiente sin el IVA
    del 21 %.
-   **Impuesto:** mostrará el importe correspondiente al IVA del 21 %.

La tasa de la entrada es un importe fijo de **3 €**.

### Funcionamiento

El precio total de la entrada debe incluir el precio de la entrada más
la tasa fija:

`Precio total = Precio de la entrada + Tasas`

A partir del precio total, Odoo calculará automáticamente:

-   **Precio sin IVA:** se obtiene dividiendo el precio total entre
    1,21.
-   **Impuesto:** se obtiene restando al precio total el precio sin IVA.

### Ejemplo de cálculo

Si el precio total de una entrada es de 27 €, el desglose será:

  Concepto           Importe
  ---------------- ---------
  Precio total       27,00 €
  Precio sin IVA     22,31 €
  IVA (21 %)          4,69 €

### Requisitos

-   El campo **Precio total** será editable.
-   Los campos **Precio sin IVA** e **Impuesto** serán de solo lectura.
-   Los importes calculados deberán actualizarse automáticamente cuando
    cambie el precio total.
-   La tasa de 3 € debe mantenerse como importe fijo e incluirse en el
    precio total.

------------------------------------------------------------------------

