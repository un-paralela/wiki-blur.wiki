<p align="center"><img src="http://novus.kairos.team/images/LOGOSIMBOLO_A_COLOR_LATERAL.png" height="200"></p>

# Efecto borroso

Dentro de esta wiki se explicará el efecto borroso desarrollado con múltiples herramientas de forma paralela para imágenes de 720, 1080 y 4000p. Los herramientas utilizadas fueron:

* [POXIS](https://es.wikipedia.org/wiki/POSIX)
* [OpenMP](https://es.wikipedia.org/wiki/OpenMP)
* [CUDA](https://es.wikipedia.org/wiki/CUDA)

Todo esto con el fin de ver como la programación paralela puede reducir los tiempos de ejecución de un programa o una aplicación y de igual forma aprovechar recursos de nuestras máquinas que no logramos utilizar completamente si solo se piensa de forma secuencial.

## Algoritmo efecto borroso
El método utilizado fue el [desenfoque gaussiano](https://es.wikipedia.org/wiki/Desenfoque_gaussiano). Este algoritmo define básicamente que el nuevo valor de un pixel va a ser el resultado del promedio de los pixels vecinos de pixel original. La cantidad de pixels que se van a promediar depende de un valor llamado kernel el cual indica un radio para dicho promedio.

<p align="center"><img src="https://github.com/un-paralela/wiki-blur/blob/develop/images/kernel_3.png"></p>

En la imagen se muestra el desenfoque gaussiano para un pixel con un kernel (radio) de 3, es decir, los pixels vecinos que estén a 1 pixel de distancia del pixel original.

<p align="center"><img src="https://github.com/un-paralela/wiki-blur/blob/develop/images/kernel_5.png"></p>

En esta imagen se muestra ahora el desenfoque gaussiano para un pixel con un kernel de 5, es decir, los pixels vecinos que estén a 2 pixels de distancia del pixel original.
Este proceso se aplica a cada uno de los pixels de una imagen y, para las imágenes que se utilizaron, en cada uno de sus canales, es decir, para una imagen RGB que contiene 3 canales.

El algoritmo en C++ que usamos para cada una de las modalidades de paralelización esta encapsulado en una función que recibe 4 parámetros y retorna un nuevo pixel, los parámetros son: indice de la fila actual, indice de la columna actual, numero total de filas, numero total de columnas. El algoritmo crea un vector de pixels el cual contendrá todos los pixels con los que se promediara el pixel actual, mediante tres ciclos for anidados recorremos cada uno de los pixels necesarios, y con los condicionales evitamos acceder a posiciones fuera de limites.

```c++
Vec3b newPixel(int fil, int col, int numFil, int numCol){
    int size = (MAX_KERNEL_LENGTH * MAX_KERNEL_LENGTH) - 1; 
    int level = MAX_KERNEL_LENGTH/2;
    Vec3b pos[size];
    for (int i = 0; i < size; ++i){
        pos[i] = 0;	
    }

    int index = 0;
    for (int k = 1; k <= level; ++k){
        for (int i = -k; i <=k; ++i){
            for (int j = -k; j <=k; ++j){
                if ( abs(i) == k || abs(j) == k){
                    if (fil + i >= 0 && fil + i < numFil  &&  col + j >= 0 && col + j < numCol){
                        pos[index]  = src.at<Vec3b>(fil + i, col + j);
                    }
                    index += 1;
                }
            }
        }
    }
    int blue = 0;
    int green = 0;
    int red = 0;
    for (int i = 0; i < size; ++i){
        blue += pos[i][0];
        green += pos[i][1];
        red += pos[i][2];
    }

    Vec3b newPixel = src.at<Vec3b>(fil, col);

    newPixel.val[0] = blue/size;
    newPixel.val[1] = green/size;
    newPixel.val[2] = red/size;

    return newPixel;
}
```

Después de tener todos los pixels vecinos necesarios del pixel en cuestión, tomamos cada uno de los componentes RGB de cada pixel y los promediamos, los resultados los asignamos a un nuevo pixel creado, y este pixel sera el pixel que retornara la función para que sea asignado posteriormente. Cabe aclarar que esta función es llamada la cantidad de  filas * columnas tenga la imagen en pixels. 

## Paralelismo
Ya que se usaron distintas herramientas para esta aplicación, la forma de paralelizar con cada una de ellas varía de cierta forma, es por ello que se explicará cómo se llego a cada una de las soluciones en cada una de las herramientas, cómo se dividió la aplicación y por qué se llegó a esa solución.
Aquí se presentan las explicaciones para cada una de las herramientas:
* [POSIX](https://github.com/un-paralela/wiki-blur/wiki/POSIX)
* [OpenMP](https://github.com/un-paralela/wiki-blur/wiki/OpenMP)
* [CUDA](https://github.com/un-paralela/wiki-blur/wiki/CUDA)