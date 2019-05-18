# Laberinto 

Hemos creado un programa que resuelve cualquier laberinto (que tenga solución) por el camino más corto y tiene las siguientes características:

* El laberinto pone la posición inicial y la meta de forma aleatoria (con ciertas condiciones).

* El usuario juega con las letras w,a,s y d para moverse arriba, izquierda, abajo y derecha para llegar a la meta.

* La maquina resuelve el laberinto, da el número mínimo de pasos y dibuja el camino más corto con flechas.

* Calcula la puntuación teniendo en cuenta el tiempo tardado y si se ha hecho en pocos pasos.

* Guarda la puntuación en un fichero y muestra el top 10.

### [Vídeo del Laberinto](https://youtu.be/UkGLcjbR2rE)

# Buscaminas:

Hemos hecho una replica del Buscaminas Clásico, que tiene las siguientes características:

* El mapa se crea de forma aleatoria y se puede eligir la dificultad (Cambiando la posibilidad de que haya más bombas).
* Se juega poniendo las coordenadas del punto (ejem 4 7) y una letra A (Abrir) o B (Bandera).
* Al eligir una casilla que tiene 0, el Buscaminas se expande mostrando muchas casillas alrededor (mediante una función recursiva).
* Se pierde al abrir una bomba y se gana cuando todas las casillas tienen bandera o fueron abiertas.
* Calcula la puntuación en función del nivel y el tiempo tardado y muestra el top 10.

## Aquí algunos ejemplos:

### Abrir una casilla con 0(coord+A):

### Antes:

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/antes_%20expandir.png)
***
### Después:

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/despues_expandir.png)
***
### Poner Bandera (coord+B):

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/Bandera.png)
***
### Abrir Bomba (perder):

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/perder.png)


### [Vídeo del Buscaminas](https://youtu.be/cbwvlOrW5SQ)

# Puntuación

Después de ganar en alguno de los juegos, el usuario puede guardar su puntuación con un Nickname, los cuales se guardan en un fichero de esta forma "Nickname.puntuación\n", después los lee, los ordena y muestra el top 10 la función Puntuaciones.
De esta forma:
![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/Puntuaciones.png)