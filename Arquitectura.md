## Resumen de arquitectura del juego
En el siguiente gráfico se observa, a grandes rasgos, cómo se compone un juego con hecho con Vainilla.

![estructura de juego vainilla](https://user-images.githubusercontent.com/12718583/31186320-b3d0b8c2-a904-11e7-9722-20892f9b802a.png)

Por simplicidad, solo se agregaron tres ejemplos de componentes pero existen muchos mas. Para simular el paso del tiempo, el juego tiene un loop "infinito" que, en cada ciclo, capturan los eventos producidos por el jugador (o _inteligencia artificial_) y llama al metodo `update()` de cada componente de la escena actual para que éstos actualicen su estado.


## Arquitectura Cliente-Servidor

Para este feature se utilizó un framework llamado Socket.IO, que permite una comunicación bidireccional basada en eventos en tiempo real entre los clientes y el servidor. Este framework esta implementado para varios lenguajes de programación, tales como Nodejs (Servidor) y Java (Clientes). El siguiente gráfico ilustra como es la comunicación entre ambas partes

![Arquitectura cliente servidor](https://user-images.githubusercontent.com/12718583/31186330-bca35d9c-a904-11e7-9d8d-53a49a3c5bd0.png)

### El Servidor
Se eligió Nodejs por 2 motivos:
* Con pocas lineas de código se puede tener una aplicación sencilla y funcionando.
* La facilidad que tiene para 