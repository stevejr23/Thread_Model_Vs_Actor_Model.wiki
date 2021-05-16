## Actor Model Vs Thread Model

> El modelo de actores tiene como objetivo facilitar el diseño de sistemas basados en concurrencia. Se basa en pequeñas entidades llamadas actores que se envían mensajes y se comportan de una manera determinada ante la recepción de cada uno. Además, los autores pueden crear otros autores y tienen la capacidad de supervisar a los actores que se crearon.
> Si un actor supervisa el trabajo de un actor hijo al que delega tareas, entonces sabrá por qué ha fallado el hijo y tendrá que ser el responsable de responder ante el error.
> Si un actor trabaja con información importante que no puede perder, entonces debe delegar las tareas propensas a fallos a sus hijos y manejar los errores ocurridos en ellos.

***
> 