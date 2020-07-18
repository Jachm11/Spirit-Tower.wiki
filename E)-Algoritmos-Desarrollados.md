## Algoritmo genético
El algoritmo funciona de la siguiente manera:
Cada vez que se termina un piso esta misma clase `Piso` llama al servidor para darle los atributos nuevos a los espectros del siguiente piso por medio de la clase `Genetic` . El server entonces, a través de cada clase enemigo llama al algoritmo genético `getGenes()` con los siguientes datos: 

* Un vector con la generación de espectros de un piso 
* Cantidad de veces que murió el jugador en el piso
* Puntaje de 0 a 100 que representa el porcentaje del puntaje total adquirido del piso
* Vida de 0 a 100 que representa el porcentaje de la vida restante del jugador

Después se calcula el fitness de los enemigos por medio de la función `EnemyFitness()` en base a los siguientes parámetros: 

* Cantidad de veces que detectó al jugador
* Cantidad de golpes que asesto el espectro
* Número de veces que el jugador lo derrotó al espectro

Así se calcula el fitness de cada espectro (cada uno tiene un peso distinto, por lo que si mato al jugador tiene ventaja sobre aquellos espectros que no lo mataron aún si estos lo detectaron muchas veces).  Con ese fitness se seleccionan a los dos padres para la siguiente generación de espectros.

Posteriormente se utiliza la función `maxToMutate()` con los datos del jugador para calcular un porcentaje de mutación que se encarga de dictar que tan pronunciada va a ser la mutación, si la hay, en un espectro (con un máximo de 40% por piso). Esto quiere decir que si ocurre una mutación va a mejorar en un rango de 0 a 40 % al enemigo según el desempeño el jugador, así el juego va a aumentar la dificultad de los enemigos según se juegue mejor.
 
Finalmente se procede a tomar aleatoriamente un gen de cada padre para que sea el del nuevo hijo. Cada gen con una probabilidad de mutar de 10%. Los genes son Velocidad de Ruta, Velocidad de Persecución y Radio o Distancia de Visión. Así retorna 3 valores uno para cada gen
 
En el caso de los primeros espectros se generan aleatoriamente ya que esta primera generación no tiene los parámetros necesarios para la mutación.

## Algoritmo A*

El algoritmo se utiliza para los enemigos. El propósito es encontrar la ruta más corta que los lleve al jugador. Para ejecutarlo se debe llamar a la función `attack()` en espectro que recibe la matriz que representa el nivel, la posición del jugador (origen) y la posición del espectro (origen) en la clase Espectro que retorna un vector de tuplas con las posiciones que debe seguir el enemigo para encontrar al jugador y lo guarda en una variable. Después con la función `getAttackResponse()` se transforma toda esa información a un string con el formato x1,y1;x2,y2;...;xn,yn y por medio del servidor se recibe esa respuesta para decirle al enemigo a cual posición moverse. 

El algoritmo funciona de la siguiente manera:

Se tiene una matriz de 25x25 (que es el tamaño del nivel) compuesta de 1s y 0s donde los 1s representan espacios donde el enemigo puede caminar y los 0s son obstáculos o paredes. Al posicionarse en la celda de origen se escoge la siguiente basandose en varios aspectos: 
* G que representa el costo del camino tomado desde el origen hasta esa celda.
* H que representa el costo de esa celda hasta el punto de destino. En su forma más simple sin contar los obstáculos ni las diagonales.
* F que es la suma de ambos valores.

En general lo que se hace es ir revisando todas las celdas adyacentes a la que se encuentra posicionado en ese momento y se escoge la que tiene menor valor de F hasta finalmente llegar al punto de destino.

En el juego se llama a esta función si el jugador se coloca en el rango de visión de los enemigos ya sea otro espectro o un ojo espectral, este les avisa al resto para que lo busquen y lo ataquen y aplican A*. Además cuando algun espectro se mueve para buscar al jugador o lo está siguiendo, le envía sus posiciones al servidor para que este lleve control de la ruta que está siguiendo y cuando el jugador sale del rango de visión o se pone en zona segura, aplican backtracking para devolverse a su ruta preestablecida.
  