Todos los proyectos de blender usados para crear los assets propios se pueden encontrar en esta [carpeta compartida](https://unioviedo-my.sharepoint.com/:f:/g/personal/uo269984_uniovi_es/EmPWc1n0JlFGuTGt75NyxUYBUEgnF1OezFyy9V4qi1O80A?e=FIzm8Y)
# Peepocar
Se ha modelado un coche low polly para que conduzca el jugador en su examen de conducir.
Además se ha añadido en Unity el giro del volante del modelo según el input de la dirección del coche del jugador.
![PeepoCar](https://unioviedo-my.sharepoint.com/personal/uo269984_uniovi_es/Documents/RAA/FotosPeepoVR/PeepoCar1.jpg)

También de han configurado los tres espejos retrovisores para que se vea el reflejo. Esto se ha implementado con tres cámaras posicionadas en los espejos, y un una Render Texture asociada a cada cámara. Estas render textures se han aplicado en el material del espejo, consiguiendo este resultado:
![Reflejo retrovisores](https://unioviedo-my.sharepoint.com/personal/uo269984_uniovi_es/Documents/RAA/FotosPeepoVR/ReflejoRetrovisores.jpg)

# Peepo
Se ha modelado un Peepo en Blender, para varias instancias de este por los niveles 2 y 3, cruzando la carretera por la que conduce el jugador. Estos son los que tendrá que esquivar, o atropellar el jugador.
![Peepo](https://unioviedo-my.sharepoint.com/personal/uo269984_uniovi_es/Documents/RAA/FotosPeepoVR/Peepo1.jpg)

Se ha rigeado el Peepo usando el pesado automático de Blender. Después se han hecho algunos ajustes para adaptar algunas partes que no habían quedado bien.

Finalmete, se ha creado una postura estática de pie, y una animación de caminar. También se han creado animaciones de expresiones faciales con la boca, pero estas todavía no han podido ser importadas a Unity con éxito.

# Otros
Para exportar algunas texturas de ambos modelos, que han sido creadas proceduralmente en Blender, se ha hecho un bake del color a una textura y posteriormente aplicada en Unity.