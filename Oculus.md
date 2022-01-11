Se ha creado un proyecto aparte para las Oculus Quest, para evitar conflictos entre las dos versiones.

En el juego se interactua con los objetos mediante el uso de manos, que controlamos con el movimiento de los mandos.

Para que un objeto pueda ser agarrado por el jugador, debe tener un rigig body, un collider y el script "OVR Grabbable".

# Bugs (que no ocurren en la versión móvil)
* Al tocar el río no se reinicia le nivel.
* Para pasar al segundo nivel necesitas al menos 5 monedas, al coger solo una el examinador cree que las cogiste todas, aunque si necesitas las 5 para la interacción con el coche para cargar el segundo nivel.
* La carga del segundo nivel tarda demasiado, se ha intentando poner en la pantalla un texto de carga, pero no se ha conseguido, al final se ha creado una escena con un texto "loading" que carga el nivel 2, esto hace que cargue más rápido, aunque no llega a aparecer el texto. 

# Controles
Caminando

    Moverse: Joystick izquierdo
    Saltar: Controlador derecho botón A
    Agarrar objecto: Gatillos laterales

Coche

    Girar: Joystick izquierdo
    Acelerar: Gatillos lateral derecho
    Frenar: Controlador lateral izquierdo
