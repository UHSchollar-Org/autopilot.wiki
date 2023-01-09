# Autopilot

#### Equipo

- Karlos Alejandro Alfonso Rodríguez (telegram: [@karlos_aar](https://t.me/karlos_aar), github: [karlosA99](https://github.com/karlosA99)) C - 311
  
- Karel Camilo Manresa Leon (telegram: [@kar3lio](https://t.me/kar3lio), github: [Kar3lio](https://github.com/Kar3lio)) C - 312
  

## Resumen

La conducción autónoma ha dejado de ser una utopía y ya es una realidad en algunos países del mundo; por lo que el objetivo de este proyecto se centra en modelar el funcionamiento de una agencia de taxis 🚕 que utiliza carros autónomos y eléctricos.

La simulación comienza desde el momento en que un cliente solicita un taxi hasta cuando llega a su destino. Se simulará todo el proceso de viaje de los autos, con el objetivo de evaluar distintas estrategias de conducción y de selección de clientes para así determinar la más eficaz para la empresa. Se utilizará inteligencia artificial para determinar la mejor ruta que puede tomar el taxi, teniendo en cuenta distancia de recogida, distancia de entrega, batería restante, etc. Además se utilizará un algoritmo genético para optimizar los parámetros de las simulaciones.

Se creará un DSL para facilitar la creación de simulaciones.

## Modelación
### Mapa
El mapa será modelado con un multigrafo dirigido, donde los nodos representarán las intersecciones de las calles y las aristas representan las calles en la vía.

#### Elementos

- Señales de tránsito
  
  - Pare
    
    - Todos los vehículos deben detenerse ante esta señal y continuar su marcha luego de un ciclo de la simulación. Se utiliza principalmente para modelar el tiempo que demora un auto en cruzar una calle que contenga dicha señal.
            
### Simulación
#### Agentes
##### Car
##### Piloto
##### Cliente
#### Generación de variables aleatorias
##### Solicitud de viaje
##### Distancia de viaje
### Inteligencia artificial
#### A*
#### Selección de cliente
#### K-means
#### Algoritmo genético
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
