Para el desarrollo del juegos se usaron diferentes estructuras de datos, que permitieron el manejo de la información del juego, la cuales se presentan a continuación.


### Vectores 
Los vectores fueron usados de una forma muy similar a lo largo del proyecto, pero en la sección en que se resaltaron más fue en el cálculo de rutas en la lógica del servidor. En esta parte su funcionalidad era la de albergar de manera ordenada las rutas que fueron calculadas para cada enemigo y posterior serían enviadas al juego. 

Del lado de Unity estos fueron usados para modificar el cambio de las posiciones de del jugador y enemigos, por ejemplo los vectores propios de Unity (Vector3 y Vector2).

### Listas simples 
Las listas fueron usadas para la implementación de un patrón Observer, que en la arquitectura se denominó "Signal". Su función principal era almacenar de forma ordenada los "listeners" y poder ser accesados de una manera simple en caso de un cambio en el objeto observado.

### Pilas
La pila también formó parte de un papel importante en el desarrollo del juego. Esta fue aplicada específicamente en el servidor, en la sección del cálculo de rutas para el enemigo. Su principal función consistió en guardar las instrucciones o rutas del enemigo para poder regresar a su posición inicial. Funciona de manera en que la instrucción que encabeza la pila es el último paso o movimiento que realizó el enemigo.