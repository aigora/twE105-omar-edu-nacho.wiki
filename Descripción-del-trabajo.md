# **Buscaminas:**

Hemos hecho una replica del Buscaminas Clásico, que tiene las siguientes características:

* El mapa se crea de forma aleatoria y se puede eligir la dificultad (Cambiando la posibilidad de que haya más bombas).
* Se juega poniendo las coordenadas del punto (ejem 4 7) y una letra A (Abrir) o B (Bandera).
* Al eligir una casilla que tiene 0, el Buscaminas se expande mostrando muchas casillas alrededor (mediante una función recursiva).
* Se pierde al abrir una bomba y se gana cuando todas las casillas tienen bandera o fueron abiertas.
* Calcula la puntuación en función del nivel y el tiempo tardado y muestra el top 10.

## Aquí algunos ejemplos:

### Abrir una casilla con 0(coord+A):

### Antes:
***
![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/antes_%20expandir.png)
***
### Después:
***
![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/despues_expandir.png)
***
### Poner Bandera (coord+B):
***
![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/Bandera.png)
***
### Abrir Bomba (perder):
***
![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/perder.png)
***
### Después de ganar
![](https://github.com/aigora/twE105-omar-edu-nacho/blob/master/images/Buscaminas/Puntuaciones.png)