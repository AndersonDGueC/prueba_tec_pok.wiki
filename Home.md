## Introducción 

Bienvenido al proyecto tarjetas Pokemon!, inicialmente indicaremos el proceso a detalle, como  cuales son los
requisitos que debe tener la página, la lógica de negocio o funcionamiento; como debe organizarse con respecto a los elementos involucrado y su interacción, y por último su despliegue.

* **Requisitos**
* **Algoritmo**
* **Descomposición de los componentes**
* **Herramientas usadas**
* **Despliege**

# Requisitos

## Características
 
1. Debe tener un listado de pokemon, donde debe aparecer al menos su foto,
nombre, número y tipo (o tipos).
2. Deben aparecer los 25 primeros pokemon (para tener la información detallada
de cada uno, tendremos que hacer una petición al servidor y recuerda que hay
un límite).
3. Los pokemon deben poder filtrarse por nombre.
4. En el listado principal debe aparecer, si el pokemon es una evolunción de otro,
de cuál proviene.
5. Usar el router de React para que, al hacer click sobre la tarjeta de un pokemon,
aparezca una pantalla de detalle con más información detallada de ese
pokemon. Por ejemplo: altura, peso, habilidades, imágenes del pokemon y sus
evoluciones
6. Usar algún tipo de transición de tu elección al mostrar/ocultar el componente
de detalle de pokemon

## Requisitos técnicos
1. La aplicación Web debe funcionar en Chrome.
2. Puede utilizar cualquier lenguaje que transpile
a JS.
3. Para la construcción de una aplicación web
debe utilizar ReactJS.
4. Puede utilizar cualquier framework CSS.
5. Si construye más funcionalidades de las
solicitadas en esta prueba, no se tienen en
cuenta a la hora de la evaluación.

# Algoritmo
Se evidencio el paso a paso para la solución de los requisitos anteriormente mencionados, vistos desde la funcionalidad de la aplicación o lógica de negocio
![Diagrama de flujo](https://github.com/AndersonDGueC/prueba_tec_pok/blob/master/img-doc/diagrama_flujo_pok.png)

# Descomposición en componentes
El cliente dio un esquema visual de como desearía que se viera, no con una exigencia de detalles, pero si con una estructura donde fuera entendible el objetivo de la página

![Componentes](https://github.com/AndersonDGueC/prueba_tec_pok/blob/master/img-doc/pokedex-2.png)

##Descripción
Podemos observa varios componentes, a continuación se describirán por el color del recuadro y su posible funcionalidad:
* _Rojo_: Corresponde al contenedor principal o componente padre, se lo nombra de esa manera,  ya que es lo 
mas probable que albergue otros componentes dentro de el, en este caso llamados componentes hijos
* _Azul_: Es un componente hijo, el cual habilita la posibilidad de buscar los pokemon
* __Naranja__: Es un componente hijo, el cual contiene las tarjetas de cada pokemon o solamente el pokemon generado en el componente de busqueda.
* __Morado__: Es la tarjeta pokemon, donde indica la descripción principal o detallada del pokemon.
