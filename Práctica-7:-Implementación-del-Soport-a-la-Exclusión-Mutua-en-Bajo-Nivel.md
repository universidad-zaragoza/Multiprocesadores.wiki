# 1. Objetivos de la sesión de prácticas

* Entender la necesidad de la atomicidad y la consistencia
* Conocer los mecnaismo hardware de una arquitectura concreta que dan soporte a la aotimicidad y la consistencia
* Implementar en ensamblador un mecanismo de sincronización basado en *spin-lock* que sea energéticamente eficiente

# 2. Resumen de la práctica

El objetivo principal de esta prática es la implementación de un mecanismo de sincronización para el acceso en exclusión mutua, directamente sobre el nivel de la arquitectura de lenguaje máquina (ALMa), sin utilizar soporte del sistema operativo. La consecución del objetivo require comprender el soport harware necesario para la implementación y conoce las instrucción que dan visibilidad a ese soporte.

Primero se realizaraán algunos ejemplos sencillos que evidencien la necesidad de utilizar instrucciones atómicas y barreras (fences). Posteriormente se implementará una estrategis de spin-lock que finalmente se mejorara para mejorar su eficiencia energética. 

# 3. Atomicidad y Consistencia

# 3.1 Suma mediante reducción con cuatro hilos

Una posible estrategia para calcular la suma de todos los componentes de un vector en un multiprocesador es realizar sumas parciales en cada uno de los procesadores y realizar una operación de reducción al terminar para realizar la suma completa. Para evitar problemas de desbalanceo, se pueden ir asignando porciones del vector a los distintos hilos (asumeindo un hilo por procesador) conforme van terminando la porción anterior. El pseudo-código a ejecutar por aparte de cada procesador sería:
```
Mientras trabjo_siponible:
  Seleccionar_porción
  Sumar_porición
  Sumar_porción en resultado_compartido
```

Escribe en C++ utilizando `std::thread` el código para realizar la suma de un vector de 10 millones de elementos sin emplear `std::atomic` ni `std::mutex`.

***Cuestión.*** ¿Será correcto el resultado del código anterior? Explica el motivo.

***Cuestión.*** Dado el código ej1-alumono.cpp Analízalo y arréglalo para que sea correcto utilizando funciones de biblioteca. Prueba su correción.

## 3.2 Suma mediante reducción con cuatro hilos y operaciones atómicas
Para resolver los problemas de atomicidad del problema anterior, se pueden emplear operaciones atómicas de ARMv8 como `ldxr/stlxr`.

Para resolver el problema de la suma incorrecta, vamos a implementar en ensamblador ARMv8 la primitiva `fetch_and_add` como una función. Esta fucnión leerá el valor de una posición de memoria y lo incrementará de manera atómica. 

Escribe el código en ensamblador ARMv8 que podría implementar `fetch_and_add`, sobre la siguiente base:

```asm
 _loop:
       ldaxr oldvalue, [@shared_counter]
       add newvalue, oldvalue, mycount
       stlxr rres, newvalue, [@shared_counter]
       cbnz rres, _loop
```

