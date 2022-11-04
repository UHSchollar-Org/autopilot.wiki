# Autopilot

#### Equipo

- Karlos Alejandro Alfonso Rodríguez (telegram: [@karlos_aar](https://t.me/karlos_aar), github: [karlosA99](https://github.com/karlosA99)) C - 311
  
- Karel Camilo Manresa Leon (telegram: [@kar3lio](https://t.me/kar3lio), github: [Kar3lio](https://github.com/Kar3lio)) C - 312
  

## Resumen

La conducción autónoma ha dejado de ser una utopía y ya es una realidad en algunos países del mundo; por lo que el objetivo de este proyecto se centra en modelar el funcionamiento de una agencia de taxis 🚕  que utiliza carros autónomos y eléctricos.

La simulación comienza desde el momento en que un cliente solicita un taxi hasta cuando llega a su destino. Se simulará todo el proceso de viaje de los autos, y se generarán en el mapa distintos eventos (posibles accidentes, roturas, cierre de calles, etc) a los que los autos sabrán reaccionar, ya sea tomando un pequeño desvío o simplemente cambiando la ruta, todo esto con el objetivo de evaluar distintas estrategias de conducción para así determinar la más eficaz para la empresa. Se utilizará inteligencia artificial para determinar la mejor ruta que puede tomar el taxi, teniendo en cuenta distancia de recogida, distancia de entrega, batería restante, intersecciones semaforizadas, etc.

Se creará un DSL para facilitar la creación de autos, clientes, mapas, incluso de simulaciones.

## Modelación
### Mapa
El mapa será modelado con un multigrafo dirigido, donde los nodos representarán las intersecciones de las calles y las aristas representan los carriles de la vía.

#### Elementos

- Señales de tránsito
  
  - Semáforos
    
    - Tienen estados en dependencia del tipo de semáforo
      
      - Rojo
      - Amarillo
      - Verde
      - Doblar izquierda
        
    - Tiempo de duración de cada estado (en las ave. pricipales el estado rojo es generalmente más corto que en otros lugares)
      
  - Prioridad
    
    - Indica si una vía es prioritaria o no, en caso de serlo, los vehículos que circulan por ella no se detienen ante una intersección (a menos que otra señal indique lo contrario); en caso de no serlo los vehículos que circulan por ella al llegar a una intersección deben detenerse o ceder el paso.
      
  - Pare
    
    - Todos los vehículos deben detenerse ante esta señal y continuar su marcha cuando sea posible
      
  - Ceda el paso
    
    - Indica la obligación de ceder el paso a los vehículos que circulan en la vía trasversal
      
  - Obligaciones de velocidad
    
    - Indica reglas en cuanto a la velocidad de los vehículos que circulan por la vía
      
    - Tipos
      
      - Máxima velocidad admitida
      - Mínima velocidad admitida
      - Mantener velocidad
        
- Carriles

  - Representados por las aristas del multigrafo dirigido
    

#### Eventos del mapa

- Eventos climatológicos
  
  - Lluvia    
  - Neblina  
  - Granizo?
    
- Eventos viales
  
  - Accidentes viales
  - Accidentes externos a la vía
  - Cierre de carriles