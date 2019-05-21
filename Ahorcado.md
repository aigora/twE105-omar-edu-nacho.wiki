Hemos programado un ahorcado basado en el clásico juego de mesa. Dicho ahorcado cuenta con cuatro categorías (películas, series, música y deportes). El usuario al comenzar tiene la opción de elegir una de estas, y a partir de ese instante, el cronómetro empezará y tendrás que resolver la frase en el menor tiempo posible, con el menor número de intentos.
El juego cuenta con 40 frases distintas para que el usuario no se aburra.
Dentro de la función 'Ahorcado' principalmente se encuentra un switch donde poder elegir la categoría, y tb cuenta con otra función llamada 'numaleatorio' que genera un numero aleatorio para poder elegir la frase.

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
 