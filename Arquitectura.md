## Resumen de arquitectura del juego
En el siguiente gráfico se observa, a grandes rasgos, cómo se compone un juego con hecho con Vainilla.

![estructura de juego vainilla](https://user-images.githubusercontent.com/12718583/31186320-b3d0b8c2-a904-11e7-9722-20892f9b802a.png)

Por simplicidad, solo se agregaron tres ejemplos de componentes pero existen muchos mas. Para simular el paso del tiempo, el juego tiene un loop "infinito" que, en cada ciclo, capturan los eventos producidos por el jugador (o _inteligencia artificial_) y llama al metodo `update()` de cada componente de la escena actual para que éstos actualicen su estado.


## Arquitectura Cliente-Servidor

Para este feature se utilizó un framework llamado Socket.IO, que permite una comunicación bidireccional basada en eventos en tiempo real entre los clientes y el servidor. Este framework esta implementado para varios lenguajes de programación, tales como Nodejs (Servidor) y Java (Clientes). El siguiente gráfico ilustra como es la comunicación entre ambas partes

![Arquitectura cliente servidor](https://user-images.githubusercontent.com/12718583/31186330-bca35d9c-a904-11e7-9d8d-53a49a3c5bd0.png)

### El Cliente
La lógica del cliente se modeló como un [Observer](https://en.wikipedia.org/wiki/Observer_pattern) donde los objetos que producen eventos implementan `Observable` y un objeto `Client`, que implementa `Observer`, es el que se encarga de enviar un _menssage_ por cada evento producido. Estos _message_ se componen de un `String` que identifica el mensaje enviado y un JSON con la información que se desea transmitir.
El siguiente es un extracto de código de la clase `Cliente`:

![implementacion Client](https://user-images.githubusercontent.com/12718583/31281740-aece842a-aa86-11e7-9631-9117e5e30671.png)

El cliente conoce la escena del juego y la url del servidor. Cuando se instancia, se crea un socket con la url pasada por parámetro, se configuran los eventos que va a recibir con el método `.on(message,function)` y luego se abre la conexión.

### El Servidor
Se eligió Nodejs con Express por 2 motivos:
* Con pocas lineas de código se puede tener una aplicación sencilla y funcionando.
* Al ser un entorno basado en eventos, se ajusta perfectamente a lo se quiere servir: los eventos de usuario.

Una vez iniciado, el servidor queda escuchando en el puerto especificado.
Cuando un jugador se conecta, el servidor crea un socket correspondiente configurado para que, dependiendo de que evento reciba, notifique al resto de los jugadores conectados utilizando la función `broadcast.emit(message,data)`. Esta función emite el mensaje especificado a TODOS los clientes conectados excepto al que emitió dicho evento.
