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
src = imread(image);
clonHilos = imread(image);
clonSecuencial = imread(image);
``` 
## Secuencial
Para hacer el efecto borroso de la imagen de manera secuencial creamos una función la cual recibira la imagen original, esta no se modificara, recorremos los pixeles de la imagen haciendo un doble for, el primero tendra los indices para las filas y el segundo los indices para las columas, dentro usamos  funcionalidades que nos provee openMP para acceder a los pixeles de la imagen. Una vez accedemos a ese pixel, decimos que sera igual a lo que me devuelva el algoritmo previamente mencionado el cual estará encapsulado en una funcion llamada newPixel, que recibe cinco parametros: indice de fila actual, indice de la columna actual, cantidad de filas , cantidad de columnas, la imagen.

```c++
double secuencial( string image){
    src = imread(image);
    clock_t timeStart, timeFinish;
    imeStart = clock();
    for(int i = 0; i < src.rows; i++)
    {
        for(int j = 0; j < src.cols; j++)
        {
            clonSecuencial.at<Vec3b>(i, j) = newPixel(i,j, src.rows, src.cols, clonSecuencial);
        }
    }
    timeFinish = clock();

    double time = (double(timeFinish-timeStart)/CLOCKS_PER_SEC);
    return time;
}
```
Ahora en el main solo basta con llamar esta funcion para hacer el efecto borroso secuencial:

```c++
secuencial(image);
``` 
## Hilos

Para el efecto borroso con hilos primero creamos una estructura la cual contendrá los datos que tiene que tener presentes cada uno de los hilos. Esto se hace por fuera del main en la parte superior del programa:

```c++
struct thread_data {
   int  start;
   int finish;
};
``` 
Le decimos al programa cuantos hilos crearemos, recordemos que la cantidad de hilos que usaremos la recibimos como parametro al ejecutar el programa. Tambien definimos cuantos elementos tendra la estructura, que son el numero de hilos.

```c++
pthread_t threads[numHilos];
struct thread_data td[numHilos];
``` 
Antes de crear los hilos, creamos una variable delta, la cual contendra el tamaño en filas que promediara cada hilo, esto lo hacemos de la siguiente manera:
```c++
delta = src.rows/numHilos;
``` 
Creamos los hilos y asignamos sus limites; en la creación de los hilos llamamos una funcion que es la funcion que ejecutara cada hilo, esta funcion la he llamdado:  runThreads

```c++
for (int i = 0; i < numHilos; ++i)
{
    td[i].start = delta * i;
    td[i].finish = (delta * i) + delta;
    rc = pthread_create(&threads[i], NULL, runThreads, (void *)&td[i]);
}
```
El siguiente código es para verificar que todos los hilos han terminado:

```c++
for (int i = 0; i < numHilos; ++i)
{
    void *ret;
    if (pthread_join(threads[i], &ret) != 0) {
        perror("pthread_create() error");
        exit(3);
    }
}
```
La funcion **runThreads** es la que define que hilo hace qué, es lo mismo que la secuencial pero subdividida por decirlo de alguna manera:

```c++

void *runThreads( void *threadarg){	

    struct thread_data *my_data;
    my_data = (struct thread_data *) threadarg;

    int start = my_data->start;
    int end = my_data->finish;

    for(int i =start; i < end; i++)
    {
        for(int j = 0; j < src.cols; j++)
        {
            clonHilos.at<Vec3b>(i, j) = newPixel(i,j, clonHilos.rows, clonHilos.cols,  clonHilos);		
        }
    }
    pthread_exit(NULL);
}
```