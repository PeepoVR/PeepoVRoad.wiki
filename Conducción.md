# Conducción
En el segundo y tercer nivel el personaje conducirá un coche por calles en las que aparecerán peepos que cruzarán la carretera y el jugador tendrá que esquivarlo, o no...

Para esto hemos implementado la lógica de conducción de un coche genérico (con dirección delatera) en el archivo [CarDriving.cs](../../tree/main/PeepoVRoad/Assets/Scripts/CarDriving.cs). El jugador configurado para la conducción se ha añadido a un prefab ([CarPlayer.prefab](../../tree/main/PeepoVRoad/Assets/GamePrefabs/CarPlayer.prefab)). Ahora cada vez que queramos un nivel con conducción solo tenemos que añadir el prefab y configurar la conducción, indicando la velocidad máxima del coche, el angulo de giro máximo de la dirección, el modelo del coche que se mostrará en el juego, y la posición de los ejes del coche en el modelo.

## Controles
Para girar se usa el joystick izquierdo del mando, pudiendo regular cuanto quiere girar el jugador.

Para acelerar y frenar se usan los gatillos del mando (R2 y L2 en un Dualshock4). De esta forma el jugador puede regular la velocidad a que velocidad quiere ir, y cuanto quiere pisar el freno. En futuras versiones estos controles se añadirán a los gatillos de las oculus quest.

## Físicas del coche
Para que el coche se sienta un poco mas real se ha implementado una aceleración y freno dependiente de la velocidad. De esta forma se simula el hecho de que al acelerar a fondo los primeros metros las ruedas derrapan, y una vez que se acerca a la velocidad máxima la aceleración disminuye considetablemente, el motor ya no da mas de si. De forma similar, al final de una frenada el coche pierde agarre y frena menos. También se ha simulado la fricción y el freno motor con una deceleración mucho menor y más progresiva que el freno.

Para gestionar las colisiones con los objetos del entono y la gravedad se ha usado un "RigidBody" con un Cube Colider ajustado a las dimensiones del coche. Ya que, un Character Controller está pensado para un personaje, y el colider no se puede adaptar a un coche.