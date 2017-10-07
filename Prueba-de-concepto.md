## Idea:

Para la prueba de concepto se quiere tener una mínima versión jugable stand-alone del [proyecto](https://github.com/lucho9292/bomberboy) de la materia _Introducción al desarrollo de videojuegos_.

En un principio se intentó extender el proyecto original pero a causa de las decisiones de diseño tomadas, resultó mas sencillo extraer algunas secciones de código e ideas y comenzar el proyecto desde cero. Los elementos que se reutilizaron fueron por un lado la generación del tablero y la lógica del imput de teclado y, por otro lado, la jerarquía de componentes de juegos y el `TileMap` (matriz) que es utilizado principalmente para obtener fácilmente cualquier componente que se almacene en él.

La desventaja de esta estructura es que hay que cada vez que se quiere eliminar un componente de juego no basta con removerlo de la escena sino que también se debe quitar del `Tilemap`.

## Implementación:

Las mecánicas incluidas en la prueba de concepto son:
* Acciones del jugador con sus respectivos controles (desplazamiento y poner bombas).
* Colisiones entre el jugador y los distintos componentes.
* Los jugadores mueren al tocar el fuego.
* Un botón provisorio de reinicio de partida.
* Powerup de incremento de bombas simultaneas en el campo y radio de explosión.
* Los powerups se destruyen con el fuego.
* Generación aleatoria de bloque destructibles.

### Desplazamiento
Para los controles del jugador se tiene la clase `KeyBinder` que captura los eventos de teclado y refleja dichos eventos en el juego. El jugador (objeto) delega la modificación de su estado al `KeyBinder` pasándose a sí mismo como parámetro.

### Colisiones
Las colisiones se chequean cuando el jugador intenta moverse. Utilizando el `TileMap` se obtienen los componentes adyacentes y consulta si luego de moverse se produce una colisión. Si una colisión es detectada, el efecto producido se delega al objeto contra el que se chocó. Por ejemplo, si el jugador choca contra un bloque, es el bloque el que decide que el jugador debe retroceder. En cambio si choca contra un powerup, aplica la mejora al jugador y desaparece.

### Muerte del Jugador
Cada instancia de `Fire` pose un ciclo de vida que dura una cantidad determinada de ciclos de juego, así como las de `Bomb`. En cada `update` las instancias de `Fire` chequean si hay colisión con algún `Player`. Si una colisión es detectada el jugador en cuestión se elimina de la escena.

### Botón de reinicio
Simplemente fue agregar un evento al KeyBinder para que cree una nueva escena y la asigna como escena actual del juego.

### Powerups
Como se mencionó anteriormente, cuando un jugador toma un powerup, éste aplica su efecto. Internamente el jugador sabe cuantas bombas puede poner simultáneamente en el tablero y el alcance de sus explosiones.

### Destrucción de powerups
Esta mecánica es muy similar (por no decir igual) a la de los bloques destructibles. Los bloques destructibles tienen una posibilidad de aparecer un powerup al ser destruidos. En un principio esto generó un problema: cuando se destruía el bloque y aparecía el powerup el fuego aún no se desvanecía y también destruía al powerup. La solución fue agregarle "estados" al fuego para que una vez que destruye un bloque, no destruya el powerup que pueda aparecer.

### Generación aleatoria de bloques destructibles
Para generar el tablero se recorren todas las posiciones disponibles intentando poner un bloque destructible en cada una. Los bloques son agregados un 95% de las veces utilizando un numero aleatorio al intentar colocarlo.
