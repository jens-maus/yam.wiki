
## WRITEREPLYTO
*NOMBRE*
     WriteReplyTo -- Editar la cabecera "Reply-To:" de un nuevo mensaje. (V2.0)

*PLANTILLA*
     ADDRESS/A

*FUNCIÓN*
     Introduce un nombre, dirección o alias en el campo "Contestar a"
     de la ventana de escritura.

*ENTRADAS*
     `ADDRESS/A`   - nombre, dirección o alias

*RESULTADOS*
     `RC` se pone a 10 si no se ha designado previamente ninguna ventana
     de escritura como "activa" por medio de [[ARexx API/MAILWRITE| MAILWRITE ]] o si se intenta
     definir más de un remitente.

*NOTAS*

*EJEMPLO*
```
         /* Definir dirección de retorno */

         MAILWRITE WINDOW 0      /* Activar la ventana de escritura */\\
         WRITEREPLYTO jose@example.net\\
```
*FALLOS*

*VÉASE TAMBIÉN*
     [[MAILWRITE| MAILWRITE ]]