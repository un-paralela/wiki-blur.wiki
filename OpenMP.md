Para hacer el efecto borroso de una imagen con openMP es un poco mas sencillo y mas fácil de entender. Primero que todo y de manera similar al método de posix, en el método main de nuestro programa(.cpp) leemos tres parámetros los cuales recibiremos como al ejecutar nuestro programa, estos son: nombre de la imagen, tamaño de kernel y numero de hilos.A continuación vemos como tomamos estos parámetros, tendiendo en cuenta que las variables las declaramos como variables globales en la parte superior del programa, adicionalmente tenemos dos lineas abajo, la primera la descomentamos cuando queramos correr el programa de manera secuencial y la segunda la descomentamos cuando queramos correr nuestro programa con hilos usando este método.

```c++
int main( int argc, char *argv[] )
{
    string image = argv[1];
    MAX_KERNEL_LENGTH = atoi(argv[2]);
    numHilos = atoi(argv[3]);
    //secuencial(image);
    runThreads(image);
    return 0;
}
```  
La manera secuencial la explique previamente en el tutorial de posix, es la misma.

## Hilos

Para ellos creamos una función la cual recibe el nombre de la imagen para la cual haremos el efecto borroso, primero le decimos al programa cuantos hilos usaremos, esto se hace, de siguiente manera:

```c++
omp_set_num_threads(numHilos);
``` 
Leemos la imagen con la ayuda de la clase Mat de openCV y calculamos el delta, el cual es el numero de filas a las cuales cada hilo calculara el promedio de pixeles por píxel:


```c++
src = imread(image);
int delta = src.rows/numHilos;
``` 
Creamos un arreglo de enteros, el tamaño estara defiinido por el numero de hilos, cada posicion del arreglo contendra el indice de la fila por la que iniciara cada hilo:

```c++
int limits[numHilos];
for (int i = 0; i < numHilos; ++i)
{
    limits[i] = delta * i  ;
}
``` 

Ahora para determinar que hará cada hilo encerramos un trozo de codigo similar al secuencial en una sentencia de openMP para indicarlo, pero, con la diferencia de que los limites de las filas se vera afectado por los limites definidos en el arreglo anterior llamado limits.

```c++
#pragma omp parallel
{
    int idHilo = omp_get_thread_num();

    int start = limits[count];
    int finish = start + delta;	

    count += 1;
    #pragma omp parallel for collapse(2) 
    for(int i = start; i < finish; i++)
    {
        for(int j = 0; j < src.cols; j++)
        {
            src.at<Vec3b>(i, j) = newPixel(i,j, src.rows, src.cols);
	}
    }
}
```