
## MAILMOVE
*NOMBRE*
     MailMove -- Mover los mensajes seleccionados a otra carpeta.  (V2.0)

*PLANTILLA*
     FOLDER/A

*FUNCIÓN*
     Mueve los mensajes seleccionados a otra carpeta

*ENTRADAS*
     `FOLDER/A`   - nombre, directorio o número de la carpeta destino; la primera carpeta de la lista ocupa la posición 0

*RESULTADOS*
     `RC` se pone a 10 si la carpeta indicada no existe.

*NOTAS*

*EJEMPLO*
```
         /* Mover los mensajes seleccionados a la carpeta Archivo */

         MAILMOVE Archivo
```
*FALLOS*

*VÉASE TAMBIÉN*
     [[NEWMAILFILE| NEWMAILFILE ]]