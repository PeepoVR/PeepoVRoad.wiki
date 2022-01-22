El nivel 1 es el que mas se parece al juego Crossy Road, en este nivel tendras que recoger las monedas ("peepoCoins") al mismo tiempo que esquivas los obstáculos.

![Vista genera Nivel 1](img/Niveles/nivel1.PNG)

Este primer es el que más libertad le da al jugador, puede explorar el escenario e interactuar con varios elementos del mismo, como algunos NPC y objetos en la versión de Oculus.

## Punto inicial del nivel
![Punto inicial nivel](img/Niveles/nivel1_1.PNG)

## Carreteras y obstáculos
En la primera parte del mapa encontramos dos carreteras por las que circulan coches a gran velocidad que deberemos esquivar al cruzar para llegar a la parte del lago. Se ha creado un script [Generador.cs](../tree/main/PeepoVRoad/Assets/Scripts/Generador.cs) genérico para utilizarlo en los coches y las barcas. Los coches se van generando con intervalos aleatorios y siguiendo el sentido de la carretera a la que pertenecen. Existen carreteras de un carril en cada dirección y carreteras de doble carril para cada dirección.

![Alrededores](img/Niveles/nivel1_2.PNG)

A continuación, encontramos el lago por el que navegan barcas que debemos aprovechar para saltar entre ellas evitando caer al agua y llegar a nuestro destino.

![Rio](img/Niveles/nivel1_3.PNG)

Finalmente, tendremos que cruzar la última carretera para llegar hasta el examinador que nos espera con el PeepoCar y pasar al nivel 2.

## Diálogos y NPCs
### Madre
El primer NPC que te encuentras es tu madre, la cual te dice que debes conseguir peepoCoins para pagar al examinador, al igual que el resto de dialogos este solo es visible cuando estas a una determinada distancia del NPC.
![PeepoMadre](img/NPC/peepoMadre.PNG)
### Examinador
Es el último NPC del Nivel 1, es el más importante también pues si no hablas con el no podrás acceder al nivel 2. Como está muy basado solo trabja si le pagas bien, asi que te pide que le traigas 5 peepoCoins, en el Nivel hay 9 asi que no debería de haber ningún problema si no consigues localizarlas todas.
![PeepoExaminador](img/NPC/peepoExaminador.PNG)
### PeepoChildreen
Están por todo el mapa, son peepos que les gusta jugar y por eso están en el parque o jugando con su pelota.
![PeepoChild](img/NPC/peepoChild.PNG)
### PeepoClown
Son peepos muy caóticos y graciosos, pero en el nivel 1 esta un poco triste por una mala inversión en NFTs... :(
![PeepoClown](img/NPC/peepoClown.PNG)
### Peepos
Este peepo se ve un poco sospechoso, pero parece que sabe de lo que habla.
![PeepoTroll](img/NPC/peepoTroll.PNG)


