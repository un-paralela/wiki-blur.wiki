<p align="center"><img src="https://upload.wikimedia.org/wikipedia/en/b/b9/Nvidia_CUDA_Logo.jpg"></p>

# CUDA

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