# Virtual Threads ### Explorar y profundizar en el modelo de Virtual Threads introducido en Java, comprendiendo su arquitectura, beneficios, limitaciones y su potencial evolución en el ecosistema del lenguaje.

## ¿Qué son los Virtual Threads?
Los Virtual Threads son una nueva forma de manejar concurrencia en Java, parte del Project Loom. Permiten crear millones de hilos ligeros, gestionados por la JVM, sin depender directamente del sistema operativo, a partir del Java Development Kit (JDK) 21, el soporte para Virtual Threads es estable y productivo, permitiendo millones de hilos concurrentes con menos consumo de memoria y CPU.

### Antes:
-Cada Thread de Java estaba atado 1:1 a un hilo del SO.

-Costoso en memoria y en cambios de contexto.

### Ahora:
-Virtual Threads permiten un modelo 1:N entre Java Threads y OS Threads.

-Más eficientes, especialmente en tareas bloqueantes como I/O.

## Arquitectura Interna
La arquitectura de Virtual Threads puede representarse así:
![image](https://github.com/user-attachments/assets/09492531-44a8-4dc8-8e36-4a6124a0648b)

Imagina que tienes una gran pizzería. Antes, cada vez que un cliente hacía un pedido, tú contratabas a una persona diferente solo para atender a ese cliente. Eso es lo que hacía Java con los Platform Threads: un hilo real del sistema para cada tarea.

_¿Cuál era el problema?_

-Si tenías 1000 clientes, necesitabas 1000 empleados.

-Muchos empleados estaban sin hacer nada mientras esperaban que el horno termine.

-Eso era muy caro y desperdiciaba recursos.

 _¿Qué cambió con los Virtual Threads?_

-Ahora imagina que en lugar de contratar 1000 personas, contratas 10 súper empleados veloces, y les das una lista enorme de pedidos. Estos empleados van saltando de tarea en tarea rápidamente.

-Mientras un pedido espera en el horno (bloqueado), el empleado va a atender otro.

-Así puedes tener miles de pedidos a la vez, usando solo unos pocos empleados.

💡 Eso es lo que hacen los Virtual Threads: muchas tareas comparten pocos hilos reales, saltando entre ellas de forma inteligente y rápida gracias al planificador de la JVM.

🟦 **Parte azul (arriba):** el mundo de Java (JVM).

Aquí es donde viven los Virtual Threads (como los pedidos).
El JVM Scheduler es como el gerente que reparte tareas entre los empleados (Platform Threads).

🔴 **Parte roja (abajo):** el mundo del sistema operativo (OS).

Aquí están los hilos reales (OS Threads) que sí se ejecutan en el CPU.
El sistema operativo también tiene su propio gerente (OS Scheduler).

=) Gracias a esto, Java puede manejar muchísimas tareas sin gastar tanto como antes.

## Comparativa: Virtual Threads vs Platform Threads

### Relación con el sistema operativo:

-Los Platform Threads (tradicionales) tienen una relación 1:1 con los hilos del sistema operativo.

-Los Virtual Threads tienen una relación 1:N, es decir, muchos hilos virtuales comparten unos pocos hilos del sistema operativo.

### Costo de creación:

-Crear un Platform Thread es costoso en términos de memoria y recursos.

-Los Virtual Threads son muy ligeros y se pueden crear por miles sin afectar el rendimiento.

### Cambios de contexto:

-En Platform Threads, el cambio de un hilo a otro lo hace el sistema operativo y puede ser pesado.

-En Virtual Threads, el cambio es manejado por la JVM y es mucho más liviano.

### Casos ideales de uso:

-Platform Threads son mejores para tareas intensivas en CPU, donde el hilo necesita estar activo todo el tiempo.

-Virtual Threads son ideales para tareas intensivas en I/O, como servidores web, donde el hilo pasa mucho tiempo esperando.

### Disponibilidad en Java:

-Ambos tipos de hilos están disponibles a partir de Java 21.

-Los Virtual Threads están listos para producción desde esa versión.

#  Ventajas de los Virtual Threads.
✅ Ligereza: millones de hilos con bajo consumo.

✅ Programación sin bloqueos complicados.

✅ Mejor rendimiento en aplicaciones servidoras y reactivas.

✅ Uso más intuitivo que CompletableFuture o frameworks como Reactor.

# Limitaciones actuales de los virtual Threads.
*  No están diseñados para tareas intensivas en CPU
Los Virtual Threads funcionan mejor en tareas que esperan (como leer archivos o acceder a internet). 
![image](https://github.com/user-attachments/assets/a42fd296-5b83-4918-b76f-071b469cb3b3)

Si les das trabajos pesados de CPU (como cálculos intensivos), no comparten bien el procesador y bloquean los recursos, perdiendo sus ventajas. Para eso, es mejor usar herramientas como parallel streams o el framework Fork/Join.

* Algunas APIs de bloqueo nativas pueden afectar su rendimiento
Si usas código que bloquea hilos a nivel del sistema operativo (como métodos synchronized pesados o librerías nativas), los Virtual Threads no pueden "soltarse" fácilmente.
Esto hace que ocupen un Platform Thread real por mucho tiempo, limitando la escalabilidad.

*  El uso indiscriminado puede saturar el scheduler
Como es muy fácil crear miles de Virtual Threads, uno podría pensar que “cuantos más, mejor”.
Pero si creas demasiados sin pensar en la carga real, puedes sobrecargar el planificador interno de la JVM, lo que resulta en peor rendimiento o comportamientos inesperados.

## Bloqueo y escalabilidad
En los Platform Threads, el bloqueo (esperar por I/O, por ejemplo) impide que el hilo trabaje en otras tareas.
En cambio, con Virtual Threads, cuando uno se bloquea, se desmonta automáticamente del hilo real, liberándolo para otras tareas. Esto permite una gran escalabilidad con menos hilos reales.

## Carrier Threads vs Virtual Threads
Carrier Threads son hilos reales del sistema operativo, usados por la JVM para ejecutar Virtual Threads.

Son como “vehículos” que llevan y traen Virtual Threads al CPU.
La JVM puede cambiar qué Virtual Thread está usando un Carrier Thread de forma dinámica.

## Crear y gestionar Virtual Threads
### Crear un Virtual Thread:
![image](https://github.com/user-attachments/assets/18b2dc3f-508c-46fd-a119-1fde5ca81fb7)

### Usar un Executor con Virtual Threads:
![image](https://github.com/user-attachments/assets/37c1047f-5803-4bb2-a8b4-0d705a861d1a)

Esto crea un pool donde cada tarea se ejecuta en un hilo virtual, perfecto para servicios concurrentes.


## Structured Concurrency (Concurrencia estructurada)
Es un nuevo modelo que organiza y controla hilos como bloques de código anidados. La idea es que si un método inicia hilos, también es responsable de esperarlos y controlarlos.
Ejemplo con StructuredTaskScope:

![image](https://github.com/user-attachments/assets/6291e964-b6f8-402d-b97f-4982657d8620)

# ¿En qué contexto es mejor usar un hilo virtual o un hilo tradicional?
### Hilos virtuales — Contextos ideales
* Servidores web y microservicios que manejan miles de conexiones concurrentes.

* Aplicaciones con mucha espera en I/O (bases de datos, archivos, red).

* Simulaciones con muchas tareas ligeras y rápidas.

* Workflows concurrentes basados en eventos, para simplificar código.

### Hilos tradicionales — Contextos ideales
* Sistemas en tiempo real que requieren control estricto de latencia.

* Aplicaciones con acceso directo a hardware o recursos del sistema.

* Procesos que necesitan prioridad o afinidad de CPU.

* Aplicaciones que usan APIs nativas o librerías que requieren hilos del sistema.


## ¿Qué otro lenguaje de programación implementa ideas similares?

![image](https://github.com/user-attachments/assets/e71226bb-65af-4625-978e-5b387d90f254)


* Go con sus goroutines: Son hilos muy livianos gestionados por el runtime de Go, permiten manejar miles o millones de tareas concurrentes con bajo costo.

* Erlang con sus procesos ligeros o actor model: Los procesos en Erlang son muy livianos y manejados por la máquina virtual de Erlang.

* JavaScrip con async/await y event loop: Aunque no son hilos, permiten manejar concurrencia con un modelo no bloqueante que evita crear hilos OS.

* Kotlin con corutinas: Implementa un modelo de concurrencia similar a los hilos virtuales pero con suspensiones ligeras y continuaciones.

## Los hilos tradicionales moriran?

Los hilos virtuales son una revolución para la concurrencia ya que son ligeros, escalables y amigables para el desarrollador. Son como el “Zaimy” de los hilos, llevando a miles de tareas sin que se sienta el tráfico. Sin embargo, no creo que vayan a mandar a la jubilación a los hilos tradicionales tan rápido. Estos últimos siguen siendo indispensables cuando se necesita un control mas preciso sobre el hardware, la prioridad de procesos o en sistemas críticos de tiempo real.

En resumen, los hilos virtuales vienen a ser la opción predilecta para la mayoría de las aplicaciones modernas, mientras que los tradicionales seguirán siendo los héroes silenciosos en tareas donde el detalle y el control no pueden dejarse al azar. Un equipo mixto que, bien manejado, llevará la concurrencia a otro nivel.



![image](https://github.com/user-attachments/assets/1c7450b0-470a-4e84-b4af-63dee92fa816)



