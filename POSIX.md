Ahora que ya sabemos cual es el algoritmo que usaremos para tomar el promedio de pixeles por pixel, en la función main de de un archivo .cpp (c++) iniciaremos leyendo los parámetros que recibiremos al ejecutar el programa, estos serán: la imagen , tamaño de kernel y numero de hilos. Como vemos a continuación:

```c++
image = argv[1];
MAX_KERNEL_LENGTH = atoi(argv[2]);
numHilos = atoi(argv[3]);
``` 

Recordemos que la declaración de estas variables las tenemos en la parte de arriba del programa como variables globales, en donde tendremos tambien variables globales de tipo Mat(openCV), que es el tipo de dato que toma la imagen como tal:

```c++
Mat src; Mat clonHilos; Mat clonSecuencial;
``` 
Nuevamente vamos al main en donde leemos la imagen con el nombre que recibimos como parametro, y creamos dos copias las cuales seran las imagenes que modificaremos posteriormente, una para los hilos y la otra para el secuencial. 

```c++
clonHilos = imread(image);
clonSecuencial = imread(image);
``` 
# Secuencial

