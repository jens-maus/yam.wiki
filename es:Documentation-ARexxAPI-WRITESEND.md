
## WRITESEND
*NOMBRE*
     WriteSend -- Enviar el nuevo mensaje.

*PLANTILLA*

*FUNCIÓN*
     Enviar el mensaje recién escrito.

*ENTRADAS*

*RESULTADOS*
     `RC` se pone a 10 si no se ha designado previamente ninguna ventana
     de escritura como "activa" por medio de [[ARexx API/MAILWRITE| MAILWRITE ]].

*NOTAS*

*EJEMPLO*
```
         /* Escribir y enviar un nuevo mensaje */

         MAILWRITE\\
         WRITETO jefe@example.com\\
         'WRITESUBJECT "¡Lo siento, pero hoy estoy enfermo!"'\\
         WRITELETTER 'work:excusas.txt'\\
         WRITESEND\\
```
*FALLOS*

*VÉASE TAMBIÉN*
     [[MAILWRITE| MAILWRITE ]], [[WRITEQUEUE| WRITEQUEUE ]]