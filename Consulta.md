# Diferencias entre Thread Model y Actor Model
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