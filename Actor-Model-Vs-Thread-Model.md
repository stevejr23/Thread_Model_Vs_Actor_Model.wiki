# Video Explicativo
https://www.youtube.com/watch?v=6ZzLMCYUvnU
# Modelo de Actores

Un actor es considerado como una primitiva unidad fundamental de computación, es “eso” que recibe un mensaje y hace un computo basado en aquel mensaje.
Un actor es una idea bastante similar a lo que se hace en programación orientada a objetos: Un objeto recibe un mensaje (llamada de un método) y hace algo dependiendo en que mensaje recibe (que método estamos llamando).
La diferencia fundamental es que los actores son completamente independientes uno del otro y nunca compartirán memoria, también es necesario mencionar que un actor puede mantener un estado privado que no puede ser modificado directamente por otro actor.  	
Propiedades de un Actor:
Un actor es un proceso con dirección, la dirección es como envías un mensaje a otro actor, los actores pueden tener varias direcciones o una única dirección, así mismo puedes asignar una sola dirección a varios actores, de esta forma es posible satisfacer las demandas de tráfico si un actor no es suficiente.

Un actor tiene las siguientes tareas:

-	Almacenar Información.
-	Recibir mensajes de otros actores.
-	Enviar mensajes a otros actores.
-	Crear actores hijos.

La información que un actor contiene no puede ser modificada por otro actor indirectamente, por ejemplo: un actor A no puede ejecutar otros procesos que cambien el estado del Actor B sin enviar un mensaje al actor B pidiéndole que realice unos cambios y devolver un mensaje de vuelta al Actor A, esto permite proteger la información que contienen los actores.
Los mensajes de los actores son por lo general asíncronos, esto significa que no es garantizado que sucedan en un orden secuencial.
Los actores solamente pueden procesar un mensaje a la vez, es por ello que puede ser muy útil crear varios actores a una dirección, como otro punto favorable los actores son capaces de crear actores hijos, en el caso de que un hijo tarde un tiempo del esperado, un actor padre puede enviar un mensaje a ese actor hijo para que lo reciba cuando se acabe de crear.

## Thread Model

Un hilo es un flujo de ejecución a través del código de proceso, con su propio contador de programa que realiza un seguimiento de qué instrucción ejecutar a continuación, registros del sistema que contienen sus variables de trabajo actuales y una pila que contiene el historial de ejecución.
Un hilo también se denomina proceso ligero. Los subprocesos proporcionan una forma de mejorar el rendimiento de las aplicaciones mediante el paralelismo. Los subprocesos representan un enfoque de software para mejorar el rendimiento del sistema operativo al reducir el subproceso de sobrecarga es equivalente a un proceso clásico.

Cada hilo pertenece exactamente a un proceso y ningún hilo puede existir fuera de un proceso. Cada hilo representa un flujo de control independiente. 

**Tipos de Hilos:**

Los hilos se implementan de dos maneras:
-	Hilos de nivel de usuario: hilos administrados por el usuario.
-	Hilos a nivel de kernel: hilos administrados por el sistema operativo que actúan sobre el kernel.


### Thread Model vs Actor Model

El modelo de actores tiene como objetivo facilitar el diseño de sistemas basados en concurrencia. Se basa en pequeñas entidades llamadas actores que se envían mensajes y se comportan de una manera determinada ante la recepción de cada uno. Además, los autores pueden crear otros autores y tienen la capacidad de supervisar a los actores que se crearon.
Si un actor supervisa el trabajo de un actor hijo al que delega tareas, entonces sabrá por qué ha fallado el hijo y tendrá que ser el responsable de responder ante el error.
Si un actor trabaja con información importante que no puede perder, entonces debe delegar las tareas propensas a fallos a sus hijos y manejar los errores ocurridos en ellos.

**Bibliografía:**

* How the Actor Model Meets the Needs of Modern, Distributed Systems • Akka Documentation. (n.d.). Lightbend. https://doc.akka.io/docs/akka/current/typed/guide/actors-intro.html+
* Introduction to Threads and Multithreading in OS | Studytonight. (n.d.). Study Tonight. https://www.studytonight.com/operating-system/multithreading