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