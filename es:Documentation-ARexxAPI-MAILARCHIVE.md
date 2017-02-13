
## MAILARCHIVE
*NOMBRE*
     MailArchive -- Mover los mensajes seleccionados a otra carpeta.

*PLANTILLA*
     FOLDER/A

*FUNCIÓN*
     Mueve los mensajes seleccionados a la carpeta que se indique.

*ENTRADAS*
     `FOLDER/A`   - nombre, directorio o posición de la carpeta destino; la primera carpeta de la lista de carpetas ocupa la posición 0

*RESULTADOS*
     `RC` se pone a 10 si la carpeta indicada no existe.

*NOTAS*
     Superado por [[MAILMOVE| MAILMOVE ]] en la V2.0+.  No lo utilice en nuevos scripts.

*EJEMPLO*
```
         /* Mover los mensajes seleccionados a la carpeta Archivo */

         MAILARCHIVE Archivo
```
*FALLOS*

*VÉASE TAMBIÉN*
     [[MAILMOVE| MAILMOVE ]]