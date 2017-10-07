## Caso de uso:
### Normalizar el tablero:
![publicacion_de_tablero](https://user-images.githubusercontent.com/12718583/31307643-e5c104c2-ab3e-11e7-9ad0-921e429c0065.jpg)
* Cuando el primer jugador se conecta, se genera un tablero que luego es publicado al servidor.
* Los jugadores subsecuentes deben poder tomar la configuración de tablero desde el servidor para que todos vean el mismo tablero.
* No será tomado en cuenta el caso del botón Reset ya que es una funcionalidad provisoria.

### Publicar aparición de Powerups (No logrado)
* Cuando un powerup aparece en cualquiera de los terminales, debe ser publicado en el servidor y replicado en el resto de los terminales para que las no halla inconsistencia entre los distintos tableros.
*Esta funcionalidad pasa a la siguiente iteración junto con las tareas de la iteracion 3