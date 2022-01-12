El nivel 2 tiene lugar en la peepoCity, aquí tendras que esquivar a los peatones hasta llegar al final del nivel.
(Todavia queda por meter los modelos de los peepos).

![Ciudad punto inicial](img/Niveles/peepoCity1.PNG)

![Ciudad alrededores](img/Niveles/peepoCity2.PNG)

## Peatones añadidos!
¡Ya puedes atropellar a los peepos! Esquivalos para sacar el ansiado carnet de conducir, si atropellas a dos te suspenden. (Lo normal sería con 1 atropello, pero el examinador está muy basado)
![Peatones](img/Niveles/ciudadPeatones.PNG)
![Peatones 2](img/Niveles/peatones.PNG)
## Detalles de la ciudad
Ahora que ya estan los peepos la ciudad se siente mas viva, tambien se cambiaron los bordillos para que sean mas realistas, se añadieron posters por la ciudad como easter-egg.
![Posters por la ciudad](img/Niveles/poster.PNG)

## Optimizaciones
En el Sprint 3 se presento mas bien un mock up del nivel 2, estaba hecho un poco corriendo y mal. Habia muchisimos poligonos superpuestos, y muchisimos otros que ni se llegaban a ver. Principalmente en el suelo y algunos edificios.
![Wireframe del Nivel2](img/Niveles/wireframe.PNG)

Asi que se quitaron los suelos modelados y se sustituyeron por un plano con una textura, cumple la misma funcion pero consume infinitamente menos recursos.
![Suelos Planos](img/Niveles/suelos.PNG)

En cuanto a los edificios se quitaron algunos tejados que no se veian, o partes que tenian un exceso de poligonos. El cambio principal fue que quitamos los mesh collider, y pusimos box collider en su lugar, consumen menos recursos y dan menos problemas con las colisiones del coche.
![Edificios reajustados](img/Niveles/tejados.PNG)