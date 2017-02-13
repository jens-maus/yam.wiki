
## WRITECC
*NOMBRE*
     WriteCC -- Editar la cabecera "CC:" de un nuevo mensaje.  (V2.0)

*PLANTILLA*
     ADDRESS/A/M,ADD/S

*FUNCIÓN*
     Introduce uno o más nombres, direcciones o alias en el campo
     "Copias para" de la ventana de escritura.  YAM resolverá los
     nombres y alias según la información disponible en el listín
     de direcciones.

*ENTRADAS*
     `ADDRESS/A/M`   - lista de nombres/direcciones/alias\\
     `ADD/S`         - impedir que la nueva información sustituya a la ya presente en el campo "Copias para"\\

*RESULTADOS*
     `RC` se pone a 10 si no se ha designado previamente ninguna
     ventana de escritura como "activa" por medio de [[MAILWRITE| MAILWRITE ]].

*NOTAS*

*EJEMPLO*
```
         /* Añadir algunos destinatarios CC a un mensaje */

         MAILWRITE WINDOW 0      /* Activar la ventana de escritura */\\
         'WRITECC "George Bush" "jose_perez" "carolina@example.com" ADD'\\
```
*FALLOS*

*VÉASE TAMBIÉN*
     [[MAILWRITE| MAILWRITE ]]