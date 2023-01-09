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
