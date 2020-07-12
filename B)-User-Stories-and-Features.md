1. Yo como usuario deseo que el programa se ejecute en windows para que sea más accesible.
     1. Investigacion de Unity como motor de juegos en Windows.
     1. Investigacion de servidores TCP en windows.

1. Yo como usuario quiero que toda la lógica del juego se encuentre en un servidor para distribuir el uso de recursos.
     1. Crear un servidor TCP de C++ en windows que permita varios clientes.
     1. Crear un proyecto de Unity que funcione como cliente para el servidor.
     1. Implementar una clase para almancenar los datos de cada cliente.
          1. Puntaje.
          1. Espectros.
          1. Ubicacion y estado (vidas, visibilidad) del jugador.
          1. Enemigos.
          1. Nivel(Scene).

1. Yo como usuario quiero poder visualizar los datos de la partida para evidenciar el estado del jugador.
     1. Crear un menu para iniciar la partida.
     1. Agregar al GUI las vidas del jugardor.
     1. Agregar al GUI la cantidad de tesoros encontrados .
     1. Agregar al GUI el puntaje total obtenido.
     1. Agregar al GUI un minimapa (No el diseño solo la logica).
          1. Posicion del jugador.
          1. Posicion de los espectros. 
     1. Agregar pausa? 

1. Yo como usuario deseo controlar un personaje para progresar en el juego. (Clase jugador)
     1. Metodos para movimiento.
     1. Metodos para ataque.
     1. Propiedades e interacciones.
         1. Propiedad escudo.
         1. Propiedad de visibilidad.
         1. Abrir cofre.
         1. Recibir daño (de enemigos o ambiente)

1. Yo como usuario quiero enfrentar tener enemigos durante por cada piso para agregar dificultad al juego.
     1. Crear una clase abstracta enemigo.
          1. Movilidad.
          1. Propiedades (e.g vida, herible, matable...).
    1. Crear clase Espectro (Hereda de enemigo).
         1. Ruta normal.
         1. A* para persecucion.
         1. Backtraking para devolverse a la ruta normal.
         1. Algoritmo Genetico para spawn.
              1. Velocidad de ruta.
              1. Velocidad de persecucion.
              1. Distacion de vision.
         1. Subclase Espectro Rojo.
         1. Subclase Espectro Azul.
     1. Crear clase Jefe (Hereda de enemigo).
     1. Crear clase Raton (Hereda de enemigo).
         1. Movimiemto aleatorio.
         1. Colisiones con el jugador.
     1. Crear clase Ojo espectral (Hereda de enemigo).
         1. Comunicacion con los espectros (Sonido).
         1. Interaccion con espectro azul.
         1. Movimiento?

1. Yo como usuario quiero obtener beneficios en el juego para ayudar con el avanzar en cada nivel.
      1. Crear clase abstracta Objeto.
            1. Solido
            1. Interaccion 
            1. Luminucidad
      1. Crear clase Jarron (Hereada objeto).
           1. Implemetacion de contenido.
           1. Reasiganacion de vida.
      1. Crear clase Cofre (Hereada objeto).
           1. Implemetacion de contenido.
           1. Reasignacion de puntaje.
      1. Crear clase proyectil (Hereada objeto)
           1. Movimiento
           1. Despawn
           1. Subclase Bola de fuego
           1. Subclase flecha? 
      1. Crear clase antorcha (hereda Objeto)
      1. Crear clase abstracta trampa (No recorrible)
           1. Crear subclase pua?
           1. Crear subclase llama?
           1. Crear subclase Lanza Flechas?
1. Yo como usuario quiero que hayan niveles para aumentar la aumentar la dificultad y fijar un meta.
     1. Planerar el diseño de cada nivel
           1. Diseño del minimapa
           1. Rutas de espectros
           1. Ubicaciones de cofres y enemigos simples 
           1. Ubicaciones de trampas
     1. Crear clase abstracta Zona
           1. Crear subclase Zona segura
           1. Crear subclase zona de daño (eg lava, puas, llamas) (Recorrible)
           1. Crear subclase Hueco/piso falso 

1. Yo como usuario quiero una interfaz grafica llamativa para tener una mejor experiencia de usuario.
     1. Diseño de personaje
          1. Animacion
          1. Sprite
          1. Sonido
     1. Diseño de espectro
          1. Animacion
          1. Sprite
          1. Sonido
     1. Diseño de enemigos
          1. Animacion
          1. Sprite
          1. Sonido
     1. Diseño de jefe
          1. Animacion
          1. Sprite
          1. Sonido
     1. Diseño de objetos
          1. Animacion
          1. Sprite
          1. Sonido
     1. Diseño de escenario
          1. Sprite
          1. Sonido
          1. Musica
     1. Diseño de zonas
          1. Animacion
          1. Sprite
          1. Sonido

# Features

* Acceso a un servidor para el manejo del juego
* Jugabilidad y movimiento a lo largo de un mapa
* Enemigos y objetos que dificultan el avance del jugador
* Un Jefe que de cierre al juego.
* Distribución del juego por medio de pisos.

 