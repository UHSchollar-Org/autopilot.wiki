## Pilang
Pilang es un lenguaje de tipado dinámico implementado en Python.
### Tipos de datos
Entre los tipos del lenguaje están:

* Bool
  * Obviamente hay dos valores booleanos y un literal para cada uno, `true` y `false`.
* Number
  * Pilang solo tiene un tipo numérico: flotantes de doble precisión.
* String
  * Representa cadenas de caracteres y está encerrado entre comillas dobles, `"string"`.
* Null
  * Representa la no existencia de valor

### Expresiones

#### Aritméticas

Operaciones soportadas:

* suma ( + )

* resta ( - )

* multiplicación ( * )

* división ( / )

* resto ( % )

Estas operaciones solo se pueden realizar entre datos tipo `Number`, a excepción de la suma que es posible utilizarla para concatenar datos de tipo `String`.

#### Comparación

Operaciones soportadas:

* menor que (a < b)

* menor o igual que (a <= b)

* mayor que (a > b)

* mayor o igual que (a >= b)

* igual que (a = b)

* diferente (a != b)

Estos operadores retornan un tipo `Booleano` y solo podemos comparar datos de tipo Number; a excepción de "igual que" y "diferente", que comprueban la igualdad para cualquier valor del mismo tipo y en caso de hacerlo para valores de distintos tipos retornará `false`.

#### Lógicas

Operadores soportados:

* not ( !a ): retorna `false`si a es `true`y viceversa.

* and (a and b) : retorna `true`si a y b son ambos `true`, en caso de ser `false` el primero, no es necesario evaluar el segundo.

* or (a or b): retorna `true`si alguno de los dos valores (o los dos) es `true`, en caso de ser `true`el primero, no es necesario evaluar el segundo.

#### Agrupamiento

Para agrupar utilizaremos los paréntesis.

### Declaraciones

### Variables

### Control de flujo

### Funciones
