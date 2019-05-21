# Laberinto 

Hemos creado un programa que resuelve cualquier laberinto (que tenga solución) por el camino más corto y tiene las siguientes características:

* El laberinto pone la posición inicial y la meta de forma aleatoria (con ciertas condiciones).

* El usuario juega con las letras w, a, s y d para moverse arriba, izquierda, abajo y derecha para llegar a la meta.

* La maquina resuelve el laberinto, da el número mínimo de pasos y dibuja el camino más corto con flechas.

* Calcula la puntuación teniendo en cuenta el tiempo tardado el número de pasos.

* Guarda la puntuación en un fichero y muestra el top 10.

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Laberinto/mapa_lab.png)

La función más importante del Laberinto es `avanzar_4_sentidos` es una función recursiva, que desde un punto inicial se expande en 4 dirección (arriba, derecha, abajo, izquierda) y se vuelve a expandir en esos 4 puntos, pero con unas condiciones (para controlar su crecimiento) entre ellas que no haya pared (X o -1) en esa posición, que no se expanda a una posición donde se llegó en menos pasos (en cada casilla se va poniendo el número de pasos necesarios para llegar a la casilla desde la posición inicial), que no se salga de la matriz y que por ejemplo si en la meta hay el número 20 (se llegó en 20 pasos) y por una rama va por el número 21, pues que no siga por esa rama. Mientras se expande en cada dirección se va guardando las posiciones de los puntos seguidos en un vector llamado `puntos_camino` y cada vez que se llega a la meta se pasa esas posiciones a los vectores `v_x` y `v_y` como cada vez se llega a la meta por un camino más corto, al final en esos vectores quedan las posiciones (en orden) del camino más corto a la meta.

Si quiere ver gráficamente cómo funciona un resolvedor de laberinto, le recomiendo este [vídeo](https://www.youtube.com/watch?v=GBkOXoQoi-M).

Ya tenemos las posiciones del camino más corto y ahora una función muy interesante también es `imprime_matriz_con_flechas` lo que hace es la resta de las coordenadas de una posición y la anterior ejem (3,2)-(3,3)=(0,-1) -1 en el eje Y significa que se ha movido hacía arriba por lo que dibujará en esa posición `^`, otro ejem (2,7)-(1,7)=(1,0) 1 en eje X significa un movimiento a la derecha, dibujará `>`, etc...(<,>,v,^). Esta función se apoya en la función `Resta` que devuelve 2 valores (resta en el eje X e Y) uno mediante la función y otro mediante un puntero.

Este es el resultado:

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Laberinto/mapa_con_flechas_lab.png)

`jugar_lab` Esta función permite al usuario moverse con las teclas (w, d, s, a), devuelve el número de pasos y se acaba cuando llega a la meta.

`ti=clock();`***
`while(v_x[i-1]!=x_fin||v_y[i-1]!=y_fin){//Mientras no se llegá a la meta`***
	`tf=clock();`***
	`if((tf-ti)/CLOCKS_PER_SEC>0.2){//Es decir tiempo entre pasos es al menos de 0.2 segundos`***
		`ti=clock();`***
		`system("cls");`***
		`imprime_matriz_lab(mapa,v_x[i],v_y[i],x_fin,y_fin);`***
		`i++;`***
	`}`***
`}`
Esta parte del código hace que la maquina resuelva el laberinto (por el camino más corto) moviendo la O a la M (con 0.2 segundos entre pasos). 


### [Vídeo del Laberinto](https://youtu.be/UkGLcjbR2rE)

# Ahorcado

Hemos programado un ahorcado basado en el clásico juego de mesa. Dicho ahorcado cuenta con cuatro categorías (películas, series, música y deportes). El usuario al comenzar tiene la opción de elegir una de estas, y a partir de ese instante, el cronómetro empezará y tendrás que resolver la frase en el menor tiempo posible, con el menor número de intentos.
El juego cuenta con 40 frases distintas para que el usuario no se aburra.
Dentro de la función 'Ahorcado' principalmente se encuentra un switch donde poder elegir la categoría, y también cuenta con otra función llamada 'numaleatorio' que genera un numero aleatorio para poder elegir la frase.

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Ahorcado/Categorías.png)

Cada frase está dentro de una misma estructura llamada 'pal', es básicamente una cadena de caracteres compuesta por cadenas de caracteres.
Una vez elegida la categoría (si no elige ninguna opción correcta redirigirá al usuario a volver a elegir) te lleva a la función llamada 'principal', con la palabra ya elegida y la letra que introduce el usuario.
Lo primero que hace esta función es abrir el fichero 'puntuacion_ahorcado.txt' que contiene las puntuaciones anteriores del ahorcado, en modo añadir, para posteriormente incluir tu puntuación.
Ahora es cuando empleamos la librería 'time.h' para medir el tiempo que tarda el usuario desde que elige la categoría hasta que termina.
Entramos en un while que se repetirá hasta que ganes, o por el contrario tus fallos sean igual al número de fallos máximos permitidos.
Lo primero que hace este while(1) es igualar los fallos a la función llamada 'ahorcado'.
La tarea de esta función es la de comprobar si la letra introducida por el usuario se encuentra dentro de las que contiene la frase. Va comprobando una a una las posiciones de la cadena de carácter de la frase, de manera que si es igual, imprime en ese lugar la letra introducida, pero si no, introduce un '_' , y devuelve a la función devuelve un 0 si es igual, 1 si no se encuentra entre las letras, y -1 si ha ganado.

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Ahorcado/Comienzo.png)

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Ahorcado/Fallos.png)

Ahora volvemos a la función 'principal' donde, si hemos ganado entra en un if que para el tiempo, además de hacer un pequeño algoritmo donde calcula tu puntuación según el tiempo tardado y los fallos que has tenido.

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Ahorcado/Ganado.png)

A continuación te pide que introduzcas un nickname para imprimirlo junto a la puntuación obtenida en el fichero 'puntuacion_ahorcado.txt', para ello usamos la función 'Puntuaciones', común en todos los juegos.
Si no hemos ganado, es decir si la función 'ahorcado' no devuelve un -1, va disminuyendo, y si llega a 0 intentos, nos lleva a la última función del ahorcado, llamada 'imprime_ahorcado', que como bien indica su nombre, va imprimiendo el ahorcado en pantalla en función de los intentos que te quedan. 

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Ahorcado/Perdido.png)

Si estos son 0, la función devuelve un 1, y entra en un if donde te imprime por pantalla que has perdido y cual era la frase que se buscaba.
 

# Buscaminas:

Hemos hecho una replica del Buscaminas Clásico, que tiene las siguientes características:

* El mapa se crea de forma aleatoria y se puede eligir la dificultad (Cambiando la posibilidad de que haya más bombas).
* Se juega poniendo las coordenadas del punto (ejem 4 7) y una letra A (Abrir) o B (Bandera).
* Se pierde al abrir una bomba y se gana cuando todas las casillas tienen bandera o fueron abiertas.
* Calcula la puntuación en función del nivel y el tiempo tardado.

## Aquí algunos ejemplos:

### Abrir una casilla con 0 (coordenadas + A):

### Antes:

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/antes_%20expandir.png)
***
### Después:

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/despues_expandir.png)
***
### Poner Bandera (coordenadas + B):

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/Bandera.png)
***
### Abrir Bomba (perder):

![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/perder.png)

`crear_buscaminas` Esta función recorre la matriz y pone las bombas (-1) de forma aleatoria en cada posición (pone más o menos dependiendo del nivel) y después pone en cada casilla (que no tenga bomba) el número de bombas que tiene alrededor y usa la función `bombas_alrededor` que recibe la matriz y 2 coordenadas (x,y) y devuelve el número de bombas alrededor de esa posición.

La función `Expandir` es recursiva y se activa cuando el usuario abre una casilla con 0, lo que hace es expandirse en las 8 dirección (agregando esas 8 casillas como elegidas por el usuario por lo que se muestran) y se vuelve a expandir cada una de esas casillas si: tienen cero y están dentro de la matriz.

Utiliza las funciones: `dentro_matriz` (devuelve 0 si no está dentro y 1 en caso contrario), esta_en_vector (devuelve 0 si el punto ya fue elegido antes) y `agregar`(añade un punto a los puntos elegidos por el usuario).

La función `jugar` imprime las bombas como "X" y los puntos de la matriz como ".", menos los puntos que ha elegido el usuario que pone el número en la casilla o una B, en función si esa coordenada lleva asociada la letra A o B.

### [Vídeo del Buscaminas](https://youtu.be/cbwvlOrW5SQ)

# Puntuación

Después de ganar, el usuario guarda su puntuación con un Nickname, el cual se añade al fichero correspondiente al juego. Posteriormente la función `Puntuaciones` lee el fichero guardado los Nicknames y las puntuaciones en un vector de tipo usuario (una estructura que guarda una cadena de caracteres y un entero), los ordena por puntuaciones y muestra el Top 10.

De esta forma:
***
![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/Puntuaciones.png)