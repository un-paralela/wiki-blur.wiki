<p align="center"><img src="https://upload.wikimedia.org/wikipedia/en/b/b9/Nvidia_CUDA_Logo.jpg"></p>

# CUDA
* [Introducción](#introducci%C3%B3n)
* [Efecto borroso](#efecto-borroso)
***
El código de la aplicación se encuentra [aquí](https://github.com/un-paralela/wiki-blur/blob/develop/CUDA/Blur.cu)
***
## Introducción
> CUDA son las siglas de Compute Unified Device Architecture (Arquitectura Unificada de Dispositivos de Cómputo) que hace referencia a una plataforma de computación en paralelo incluyendo un compilador y un conjunto de herramientas de desarrollo creadas por nVidia que permiten a los programadores usar una variación del lenguaje de programación C para codificar algoritmos en GPU de nVidia.

Mediante CUDA podemos hacer uso de los núcleos presentes en una tarjeta gráfica NVIDIA, y gracias a la gran cantidad de los mismos se pueden realizar muchas tareas de forma paralela reduciendo en gran medida el tiempo de ejecución.

Para poder entender la diferencia de núcleos entre la CPU (**C**entral **P**rocessing **U**nit) y la GPU (**G**raphics **P**rocessing **U**nit) se tiene la siguiente imagen en donde se muestra la cantidad de núcleos que se tiene en CPU vs la cantidad de núcleos que se tiene en GPU.
<p align="center"><img src="https://www.cnet.com/i/bto/20090401/nvidia-gpgpu-small.jpg"></p>
La idea principal de CUDA es ejecutar una porción de un código en paralelo en los núcleos de la GPU y por la cantidad de estos núcleos se disminuya el tiempo en comparación con este mismo código ejecutado de forma secuencial.

En CUDA los hilos son organizados en bloques y así mismo estos bloques son organizados en cuadrículas, como se muestra en la siguiente imagen.
<p align="center"><img src="https://hardwaresfera.com/wp-content/uploads/2017/08/nvidia-cuda-core-6.png"></p>
La cantidad de bloques por cuadrícula y la cantidad de hilos por bloque se pueden definir al momento en el que se define la parte del código que se desea paralelizar. Aquí se tiene un ejemplo de las cuadrículas, bloques e hilos.
<p align="center"><img src="https://devblogs.nvidia.com/parallelforall/wp-content/uploads/2017/01/cuda_indexing.png"></p>
Para una aplicación determinada se definió que se iban a tener 4095 bloques por cuadrícula y que cada bloque iba a tener 256 hilos. Ahora si se desea conocer el identificador de un hilo se puede obtener mediante la formula que se muestra en la imagen.

## Efecto borroso
**Nota**: Por motivos de arquitectura al momento de realizar la programación del efecto borroso no se tenía CUDA y OpenCV en un mismo computador por tanto se tuvo que definir otra forma para la lectura de la imagen sin hacer uso de OpenCV. En este caso se definieron 3 parámetros iniciales, 3 archivos con los valores de los pixels en los canales R, G y B.

***
La imagen originalmente se tiene como un arreglo de pixels de dos dimensiones, filas x columnas, pero para este caso se convirtió dicho arreglo de dos dimensiones en un arreglo de pixels largo de una sola dimensión, con la siguiente imagen se muestra un ejemplo de como se convierten estos arreglos:

<p align="center"><img src="https://github.com/un-paralela/wiki-blur/blob/develop/images/CUDA%20matrix.png"></p>

Supongamos que se tiene una imagen de tamaño 4x5, el arreglo original sería el que se muestra en la parte de arriba de la imagen, ahora este arreglo se convierte en un arreglo de una sola dimensión largo, en donde las columnas no estarán una debajo de la otra sino todas adyacentes, con esta conversión es mas sencillo crear el arreglo en memoria y enviarlo de la CPU a la GPU. La imagen anterior representa un solo canal de cierta imagen, ahora el arreglo con los tres canales sería como se muestra en la imagen inferior, ahora los canales se ubican de forma adyacente en un arreglo de una sola dimensión.

<p align="center"><img src="https://github.com/un-paralela/wiki-blur/blob/develop/images/CUDA%20matrix%20channels.png"></p>

Ya conociendo el concepto de cuadrículas, bloques por cuadrícula y de hilos por bloque, se puede definir cómo se paralelizó el efecto borroso usando CUDA. Se define que cada hilo se va a encargar del efecto borroso de un pixel específico en cada uno de sus 3 canales.

La aplicación recibe como parámetros el tamaño de la imagen, es decir, número de filas y número de columnas, además del valor del kernel y se definió que el número de hilos por bloque fuera un parámetro ingresado por el usuario. Finalmente para obtener el número de bloques por cuadrícula se obtiene según la siguiente fórmula:
<p align="center"><img src="https://latex.codecogs.com/png.latex?\huge&space;\frac{ROWS&space;*&space;COLS&space;&plus;&space;threadsPerBlock&space;-&space;1}{threadsPerBlock}"/></p>