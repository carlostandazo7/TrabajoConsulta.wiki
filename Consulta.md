# Diferencias entre Thread Model y Actor Model
### Integrantes:
* Jhoselin Guachizaca
* Carlos Tandazo 
## Thread Model
En el sistema operativo, los subprocesos, procesos delgados o subprocesos son pequeñas secuencias de tareas encadenadas que pueden ser ejecutadas por el sistema operativo.
Es un proceso ligero, porque cada proceso puede tener uno o más hilos. Cada hilo contiene una pila y un bloque de control de hilo.
* Se necesita un método para ejecutar cada uno de sus hilos.
* Es una "secuencia de actividad", independiente de objetos específicos. 
* Existe una sobrecarga en la mayoría de las máquinas de escritorio.
## Actor Model
En un nivel muy simple, un actor es una entidad que recibe mensajes, uno a la vez, y reacciona a esos mensajes. Cuando Actor recibe un mensaje , realiza alguna acción en respuesta, además, es posible que el actor decida realizar la tarea de acción en un grupo de subprocesos. Realmente no importa siempre que el actor se asegure de que solo se procese un mensaje a la vez.
* Se necesita un método para que ejecute el primer actor y este a su vez ejecutará a los que lo preceden.
* Trata sobre un objeto específico que posee su propia "secuencia de actividad".
* Simplifica el problema de sobrecarga al proporcionar actores despiertos que no ocupan un hilo a menos que deban trabajar el hilo.

### Enlace del video:
https://youtu.be/Hd6iC8FQ1L4

## Bibliografía
* Hasija, A. (2019, 16 octubre). Performance Benchmarking Akka Actors vs Java Threads. Recuperado de https://blog.knoldus.com/performance-benchmarking-akka-actors-vs-java-threads/#:%7E:text=Akka%20actors%20use%20java%20threads,have%20some%20work%20to%20do.
* GeeksforGeeks. (2020, 26 junio). Thread Models in Operating System. Recuperado 16 de mayo de 2021, de https://www.geeksforgeeks.org/thread-models-in-operating-system/