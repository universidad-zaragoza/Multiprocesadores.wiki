# Resumen
En esta práctica se analizará una solución al problema del cálculo del número **π**. El código que implementa el cálculo se compilará de tres formas según distintos objetivos: ejecución serie, paralelización automática por parte del compilador y paralelización mediante directivas OpenMP. También se medirán tiempos de ejecución de los distintos ejecutables para calcular aceleraciones (speedups) y rendimiento (MFLOPS).

1. Introducción
2. Análisis de las dependencias del código
3. Ejecución secuencial
4. Ejecución paralela
5. Bibliografía

Figure 1: Aproximación para el cálculo de **π**

# 1. Introducción

En esta práctica se va a calcular una aproximación del número **π** mediante la siguiente ecuación:

**π** = R 1041+x2 dx

Para resolver la integral se divide el dominio [0, 1] en intervalos, se calcula el valor de la función 4/(1 + x2) en el punto medio de cada intervalo y después se multiplican dichos valores por la anchura de cada rectángulo. Finalmente se suman las áreas de todos los rectángulos para obtener un valor aproximado de . Por ejemplo, el área de los 8 rectángulos mostrados en la figura 1 aproximan esta integral.

Se proporciona el código C++ que implementa este cálculo de **π**. En concreto, se presentan distintas versiones orientadas a la ejecución serie (con y sin desenrollado), paralela (paralelización automática por parte del compilador) y plantilla para la paralelización manual mediante directivas OpenMP. Su ubicación es:

***REPOSITORIO GITHUB***

# 2. Análisis de las dependencias del código

El siguiente algoritmo realiza la aproximación de **π** con nsubinterval rectángulos:

```cpp
void main(int argc, char *argv){
  int nsubintervals; // numero de subintervalos en que se divide el intervalo [0,1]
  double subinterval;
  double area = 0.0;

  nsubinterval = atoi(argv[1]);
  subinterval =  1.0 / nsubintervals;

  for (int i = 0; i < nsubintervals; i++){
    double x = (i-0.5)*subinterval;  // S1
    area = area + 4.0/(1.0 + x*x);   // S2
  }
  std::cout << "Valor de pi aproximado: " << area << std::endl;
}
```

Analiza las dependencias de este código.

# 3. Ejecución secuencial

## 3.1. Experimento 1: Programa Serie

```cpp
#include <iostream>
#include <ctime>
#include <chrono>

void main(int argc, char **argv){
  double nsubintervals;
  double x, pi, area, subinterval;
  int i;
  int count1, count2, cr;

  nsubintervals = atof(argv[1]);

  std::cout << "Nº de procesadores: 1" << std::endl;
  std::cout << "Nª de threads: 1" << std::endl;
  std::cout << "Resolución de los relojes:" << std::endl;
  std::cout << " - system_clock(std::clock): " << 1e6/CLOCKS_PER_SEC << " us -- " << CLOCKS_PER_SEC/1e6 << " MHz" << std::endl;

  std::clock_t t_start1 = std::clock();
  auto t_start2 = std::chrono::high_resolution_clock::now();

  subinterval = 1.0 / nsubintervals;
  area = 0.0;

  for (int i = 0; i < nsubintervals; i++){
    double x = (i-0.5)*subinterval;  // S1
    area = area + 4.0/(1.0 + x*x);   // S2
  }

  pi = subinterval*area;

  auto t_end2 = std::chrono::high_resolution_clock::now();
  std::clock_t t_end1 = std::clock();
  std::chrono::duration<double> elapsed_seconds2 = t_end2-t_start2;

  std::cout << "***************************************" << std:endl;
  std::cout << " PIcalculado =" << pi << std:endl;
  std::cout << " PIreal = 3.1415926535897932385" << std:endl;
  std::cout << std:endl;
  std::cout << "*** tiempos ***" << std:endl;
  std::cout << "CPU clock = " << (((float)(t_end1-t_start1))/CLOCKS_PER_SEC) << std::endl;
  std::cout << "Wall Clock = " << elapsed_seconds2.count() << std::endl;
  std::cout << "-----------------------------------------" << std:endl;

}
```

Compila el código pi_serie.cpp en pilgor:

`$ g++ -g -O3 pi_serie.cpp -o pi_serie`

Las opciones de compilación se describen en la documentación del compilador `$ man g++`.

A falta de informe de compilación, observa las anotaciones del código fuente generadas por el compilador:
$ er_src pi_serie
//objdump?

Ejecuta el binario generado. Anota su tiempo de ejecución y calcula los MFLOPS alcanzados.

## 3.2. Experimento 2: Desenrollado de bucle

```cpp
#include <iostream>
#include <ctime>
#include <chrono>

void main(int argc, char **argv){
  double nsubintervals;
  double x, pi, varea[4], subinterval;
  int i;
  int count1, count2, cr;

  nsubintervals = atof(argv[1]);

  std::cout << "Nº de procesadores: 1" << std::endl;
  std::cout << "Nª de threads: 1" << std::endl;
  std::cout << "Resolución de los relojes:" << std::endl;
  std::cout << " - system_clock(std::clock): " << 1e6/CLOCKS_PER_SEC << " us -- " << CLOCKS_PER_SEC/1e6 << " MHz" << std::endl;

  std::clock_t t_start1 = std::clock();
  auto t_start2 = std::chrono::high_resolution_clock::now();

  subinterval = 1.0 / nsubintervals;
  varea[0] = 0.0;
  varea[1] = 0.0;
  varea[2] = 0.0;
  varea[3] = 0.0;

  for (int i = 0; i < nsubintervals; i+=4){
    double x = (i-0.5)*subinterval;  
    varea[0] = varea[0] + 4.0/(1.0 + x*x);   
    double x = (i+0.5)*subinterval;  
    varea[1] = varea[1] + 4.0/(1.0 + x*x);   
    double x = (i+1.5)*subinterval;  
    varea[2] = varea[2] + 4.0/(1.0 + x*x);   
    double x = (i+2.5)*subinterval;  
    varea[3] = varea[3] + 4.0/(1.0 + x*x);   
  }

  pi = subinterval * (varea[0] + varea[1] + varea[2] + varea[3]);

  auto t_end2 = std::chrono::high_resolution_clock::now();
  std::clock_t t_end1 = std::clock();
  std::chrono::duration<double> elapsed_seconds2 = t_end2-t_start2;

  std::cout << "***************************************" << std:endl;
  std::cout << " PIcalculado =" << pi << std:endl;
  std::cout << " PIreal = 3.1415926535897932385" << std:endl;
  std::cout << std:endl;
  std::cout << "*** tiempos ***" << std:endl;
  std::cout << "CPU clock = " << (((float)(t_end1-t_start1))/CLOCKS_PER_SEC) << std::endl;
  std::cout << "Wall Clock = " << elapsed_seconds2.count() << std::endl;
  std::cout << "-----------------------------------------" << std:endl;

}

```

Compila el programa pi_unroll4.cpp con las mismas opciones que el programa anterior.

????? objdump????  y observa las anotaciones delcódigo fuente generadas.

Ejecuta el binario generado. A partir del tiempo de ejecución, calcula el rendimiento en MFLOPS y la mejora
(speedup) respecto el código del experimento 1.

## 3.3. Experimento 3: reducción del número de operaciones

El algoritmo puede ejecutarse efectuando menos operaciones de coma flotante. Para ello, aplicamos una optimización manual: el valor de x al comienzo de cada iteración se calcula a partir del su valor en la iteración anterior. El código resultante del bucle se muestra a continuación:

```cpp
#include <iostream>
#include <ctime>
#include <chrono>

void main(int argc, char **argv){
  double nsubintervals;
  double x, pi, varea[4], subinterval;
  int i;
  int count1, count2, cr;

  nsubintervals = atof(argv[1]);

  std::cout << "Nº de procesadores: 1" << std::endl;
  std::cout << "Nª de threads: 1" << std::endl;
  std::cout << "Resolución de los relojes:" << std::endl;
  std::cout << " - system_clock(std::clock): " << 1e6/CLOCKS_PER_SEC << " us -- " << CLOCKS_PER_SEC/1e6 << " MHz" << std::endl;

  std::clock_t t_start1 = std::clock();
  auto t_start2 = std::chrono::high_resolution_clock::now();

  subinterval = 1.0 / nsubintervals;
  varea[0] = 0.0;
  varea[1] = 0.0;
  varea[2] = 0.0;
  varea[3] = 0.0;

  x = 0.5*subinterval
  for (int i = 0; i < nsubintervals; i+=4){
    varea[0] = varea[0] + 4.0/(1.0 + x*x);   
    x = x + subinterval;
    varea[1] = varea[1] + 4.0/(1.0 + x*x);   
    x = x + subinterval;
    varea[2] = varea[2] + 4.0/(1.0 + x*x);   
    x = x + subinterval;
    varea[3] = varea[3] + 4.0/(1.0 + x*x);   
    x = x + subinterval;
  }

  pi = subinterval * (varea[0] + varea[1] + varea[2] + varea[3]);

  auto t_end2 = std::chrono::high_resolution_clock::now();
  std::clock_t t_end1 = std::clock();
  std::chrono::duration<double> elapsed_seconds2 = t_end2-t_start2;

  std::cout << "***************************************" << std:endl;
  std::cout << " PIcalculado =" << pi << std:endl;
  std::cout << " PIreal = 3.1415926535897932385" << std:endl;
  std::cout << std:endl;
  std::cout << "*** tiempos ***" << std:endl;
  std::cout << "CPU clock = " << (((float)(t_end1-t_start1))/CLOCKS_PER_SEC) << std::endl;
  std::cout << "Wall Clock = " << elapsed_seconds2.count() << std::endl;
  std::cout << "-----------------------------------------" << std:endl;

}

```

Compila este programa que se encuentra en el fichero pi_unroll4_reduccion.cpp. 

????? objdump ???? y analiza las anotaciones del compilador.


Ejecuta esta nueva versión del programa. Calcula el rendimiento en MFLOPS y la mejora (speedup) respecto el código del experimento 1.

# 4. Ejecución paralela

## 4.1. Paralelización automática por parte del compilador

Compila el código pi.cpp con las opciones necesarias para que el bucle de cálculo se paralelice de forma automática y la salida del compilador muestre los bucles paralelizados. Tendrás que buscar dichas opciones en la documentación de GCC ($> man gcc).

????? Analiza la salida del compilador. Observa más detalles del proceso de compilación mediante el análisis de las anotaciones del compilador en el código fuente.

Ejecuta el programa utilizando 1, 2, 4, 8, 16 y 32 threads. Recuerda que la variable de entorno OMP_NUM_THREADS controla el número de threads que van a ejecutar un programa compilado para ejecución paralela. 

Al respecto de los tiempos de ejecución observados:
* ¿Cuál es la diferencia entre los tiempos que devuelven las funciones std::...::now y std::clock ?
* Compara el tiempo de ejecución de 1 thread con el obtenido por la versión secuencial (experimento 1).
* Calcula el rendimiento en MFLOPS alcanzado en cada ejecución.
* Calcula las aceleraciones (speedups) respecto a la ejecución de este código con 1 procesador.
* Trata de relacionar los speedups con las características de hendrix.

```cpp
#include <iostream>
#include <ctime>
#include <chrono>

void main(int argc, char **argv){
}
```
PROGRAM PI_F90
IMPLICIT NONE
real(8), PARAMETER:: nsubintervals=100000000
real(8) x, pi, area, subinterval
integer i, count1, count2, cr
integer num_procs, num_threads ! funciones
integer nprocs, nthreads ! variables
real etime, dtime
real t1, t2, tarray1(2), tarray2(2)
! nprocs = num_procs()
! nthreads = num_threads()
call system_clock(count_rate = cr)
print *," "
! print *,"Nº de procesadores"
! print *,"- num_procs: ",nprocs
! print *,"Nº de threads"
! print *,"- num_threads:", nthreads
print *,"Resolución de los relojes:"
print *,"- system_clock:",1e6/cr,"usg->",cr/1e6," MHz"
print *," "
call system_clock(count = count1) ! start timing
t2 = etime(tarray2)
t1 = dtime(tarray1)
subinterval = 1.0 / nsubintervals;
area = 0.0;
DO i = 1,nsubintervals
x = (i-0.5)*subinterval;
area = area + 4.0/(1.0 + x*x);
ENDDO
pi = subinterval*area;
! call sleep(10)
t1 = dtime(tarray1)
t2 = etime(tarray2)
call system_clock(count=count2) ! stop timing
print *,"***************************************"
print *," PIcalculado =", pi
print *," PIreal = 3.1415926535897932385"
print *,"***************************************"
print *, " "
5
! print *,"- Threads utilizados (num_threads)", nthreads
! print *, " "
print *,"*** tiempos ***"
print *,"system_clock =", (count2-count1)/1e6," sg"
print *,"dtime =", t1," sg"
print *,"etime =", t2," sg"
print *,"-----------------------------------------------"
END

## 4.2. Paralelización manual mediante directivas OpenMP

En este último experimento debes especificar de forma manual el paralelismo existente en el bucle principal del
programa. Para ello se utilizarán directivas OpenMP.
PROGRAM PI_OMP
IMPLICIT NONE
real(8), PARAMETER:: nsubintervals=100000000
real(8) x, pi, area, subinterval
integer i, count1, count2, cr
!! real(8) wtime1, wtime2
real(8) wtr, tth1, tth2
real(8) omp_get_wtick, omp_get_wtime ! funciones
integer omp_get_max_threads, omp_get_num_procs ! funciones
integer omp_get_num_threads, omp_get_thread_num ! funciones
integer omp_set_dynamic, omp_get_dynamic ! funciones
integer nprocsOMP, nthreadsOMP ! variables
integer maxnthreadsOMP, threadID ! variables
real etime, dtime ! funciones
real t1, t2, tarray1(2), tarray2(2) ! variables
maxnthreadsOMP = omp_get_max_threads()
nprocsOMP = omp_get_num_procs()
call system_clock(count_rate = cr)
wtr = omp_get_wtick() ! resolucion omp_get_wtime() en segundos
!! CALL OMP_SET_DYNAMIC(.TRUE.)
print *," "
print *,"Nº de procesadores"
print *,"- omp_get_num_procs: ",nprocsOMP
print *,"Nº de threads"
print *,"- omp_get_max_threads: ",maxnthreadsOMP
print *,"Resolución de los relojes:"
print *,"- system_clock:", 1e6/cr," usg ->", cr/1e6," MHz"
print *,"- omp_get_wtick:",1e6*wtr,"usg->",1.0/(1e6*wtr)," MHz"
print *," "
print *, "Calculando pi (nº intervalos: ", nsubintervals,")"
print *, " "
call system_clock(count=count1) ! start timing
t2 = etime(tarray2)
t1 = dtime(tarray1)
! omp_get_wtime() returns a double-precision fp value
! equal to the elapsed wall clock time in seconds
6
! since some time in the past
! wtime1 = omp_get_wtime()
subinterval = 1.0 / nsubintervals;
area = 0.0;
nthreadsOMP = omp_get_num_threads()
threadID = omp_get_thread_num()
tth1 = omp_get_wtime()
DO i = 1,nsubintervals
! threadID = omp_get_thread_num()
! print *, "Thread ",threadID, " : iteración", i
x = (i-0.5)*subinterval;
area = area + 4.0/(1.0 + x*x);
ENDDO
tth2 = omp_get_wtime()
print *,"omp_get_wtime thread",threadID,":",tth2-tth1," sg"
! call sleep(10)
! wtime2 = omp_get_wtime()
t1 = dtime(tarray1)
t2 = etime(tarray2)
call system_clock(count=count2) ! stop timing
pi = subinterval*area;
print *,"***************************************"
print *," PIcalculado =", pi
print *," PIreal = 3.1415926535897932385"
print *,"***************************************"
print *, " "
print *,"- threads utilizados:", nthreadsOMP
print *, " "
print *,"*** tiempos ***"
! print *,"omp_get_wtime = ", wtime2-wtime1, " sg"
print *,"system_clock =", (count2-count1)/1e6," sg"
print *,"dtime =", t1," sg"
print *,"etime =", t2," sg"
print *,"-----------------------------------------------"
END
Inserta las directivas OpenMP correspondientes en el fuente pi_omp.f90 (en torno al bucle principal).
Compila el código, y haz un breve análisis de la salida del compilador y de sus anotaciones en el código fuente.
Ejecuta el programa utilizando 1, 2, 4, 8, 16 y 32 threads. A partir de los tiempos de ejecución, calcula el rendimiento
en MFLOPS alcanzado en cada ejecución y las aceleraciones (speedups) respecto a la ejecución de este código con 1
procesador.
7

# 5. Planificación de iteraciones

La planificación de iteraciones puede controlarse mediante la orden SCHEDULE que se utiliza junto con la directiva
OMP_DO. Ejecuta el programa anterior con las siguientes estrategias de asignación de iteraciones a threads (sólo para
4 threads):
1. static.
2. static, con valores de chunk 1, 100 y 10000.
3. dynamic, con valores de chunk 1, 100 y 10000.
4. guided, con valores de chunk 1, 100 y 10000.
Compara los tiempos de ejecución obtenidos con las distintas estrategias de planificación y saca conclusiones de
dicha comparación.
(Optativo) Cálculo de aceleraciones en otros sistemas
Si tienes un procesador con varios núcleos (Dual-Core, Quad-Core, Hexa-Core . . . de Intel o AMD), puedes repetir
la práctica con dicho sistema. Para ello necesitarás un compilador que soporte las directivas OpenMP (gcc, icc).
Bibliografía
* Sun Studio 12 Collection: compiladores C, C++, Fortran y herramientas de desarrollo, depuración y optimización.
Su documentación puede consultarse en el siguiente enlace:
http://docs.oracle.com/cd/E19205-01/index.html