
## WRITEMAILTO
*NOMBRE*
     WriteMailTo -- Editar la cabecera "To:" de un nuevo mensaje.

*PLANTILLA*
     ADDRESS/A/M

*FUNCIÓN*
     Introduce uno o más nombres, direcciones o alias en el campo
     "Para" de la ventana de escritura, sustituyendo su contenido
     actual, si lo hay.  YAM resolverá nombres y direcciones según
     la información disponible en el listín de direcciones.

*ENTRADAS*
    `ADDRESS/A/M`   - lista de nombres/direcciones/alias

*RESULTADOS*
     `RC` se pone a 10 si no se ha designado previamente ninguna ventana
     de escritura como "activa" por medio de [[ARexx API/MAILWRITE| MAILWRITE ]].

*NOTAS*
     Superado por [[WRITETO| WRITETO ]] en la V2.0+.

*EJEMPLO*
```
         /* Definir los destinatarios primarios de un mensaje */

         MAILWRITE WINDOW 0      /* Activar la ventana de escritura */\\
         'WRITEMAILTO "George Bush" "jose" "carolina@example.com"'\\
```
*FALLOS*

*VÉASE TAMBIÉN*
     [[MAILWRITE| MAILWRITE ]]