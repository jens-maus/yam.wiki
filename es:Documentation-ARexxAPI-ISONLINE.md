
## ISONLINE
*NOMBRE*
     IsOnline -- Detectar si YAM está recibiendo o enviando correo. (V2.0)

*PLANTILLA*

*FUNCIÓN*
     Detecta si YAM está enviando o recibiendo correo, ajustando el
     código de retorno según corresponda.

*ENTRADAS*

*RESULTADOS*
     `RC` se pone a 1 si YAM está en este momento enviando o recibiendo
     correo.

*NOTAS*
     Puesto que YAM no soporta todavía varios hilos simultáneos de
     ejecución, el servidor ARexx corre en la misma tarea que el
     comando y por tanto no retorna hasta que la transferencia en
     curso ha terminado, y para entonces naturalmente devuelve 0.
     Por lo tanto, este comando sólo resulta útil al utilizar la
     preselección de correo (en cuyo caso devolverá 1 después de
     transferir todas las cabeceras y estar a la espera de recibir
     una orden del usuario) hasta que se implante la funcionalidad
     que haga posible varios hilos simultáneos de ejecución.

*EJEMPLO*

*FALLOS*

*VÉASE TAMBIÉN*