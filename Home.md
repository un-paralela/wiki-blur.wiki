<p align="center"><img src="http://novus.kairos.team/images/LOGOSIMBOLO_A_COLOR_LATERAL.png" height="200"></p>

# Efecto borroso

Dentro de esta wiki se explicará el efecto borroso desarrollado con múltiples herramientas de forma paralela para imágenes de 720, 1080 y 4000p. Los métodos utilizados fueron:

* POXIS
* OpenMP
* CUDA

Todo esto con el fin de ver como la programación paralela puede reducir los tiempos de ejecución de un programa o una aplicación y de igual forma aprovechar recursos de nuestras máquinas que no logramos utilizar completamente si solo se piensa de forma secuencial.

## Algoritmo efecto borroso
El método utilizado fue el [desenfoque gaussiano](https://es.wikipedia.org/wiki/Desenfoque_gaussiano). Este algoritmo define básicamente que el nuevo valor de un pixel va a ser el resultado del promedio de los pixels vecinos de pixel original. La cantidad de pixels que se van a promediar depende de un valor llamado kernel el cual indica un radio para dicho promedio.

<p align="center"><img src="https://github.com/un-paralela/wiki-blur/blob/develop/images/kernel_3.png"></p>

En la imagen se muestra el desenfoque gaussiano para un pixel con un kernel (radio) de 3, es decir, los pixels vecinos que estén a 1 pixel de distancia del pixel original.

<p align="center"><img src="https://github.com/un-paralela/wiki-blur/blob/develop/images/kernel_5.png"></p>

En esta imagen se muestra ahora el desenfoque gaussiano para un pixel con un kernel de 5, es decir, los pixels vecinos que estén a 2 pixels de distancia del pixel original.
Este proceso se aplica a cada uno de los pixels de una imagen y, para las imágenes que se utilizaron, en cada uno de sus canales, es decir, para una imagen RGB que contiene 3 canales.

## Paralelismo
Ya que se usaron distintas herramientas para esta aplicación, la forma de paralelizar con cada una de ellas varía de cierta forma, es por ello que se explicará cómo se llego a cada una de las soluciones en cada una de las herramientas, cómo se dividió la aplicación y por qué se llegó a esa solución.