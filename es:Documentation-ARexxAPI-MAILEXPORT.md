
## MAILEXPORT
*NOMBRE*
     MailExport -- Exportar los mensajes seleccionados a un fichero. (V2.0)

*PLANTILLA*
     FILENAME/A,ALL/S,APPEND/S

*FUNCIÓN*
     Exporta los mensajes seleccionados a un fichero, en un formato
     listo para ser usado por cualquier programa de correo que
     soporte el formato MBOX.

*ENTRADAS*
     `FILENAME/A`   - fichero en el que guardar los mensajes\\
     `ALL/S`        - exportar todo el contenido de la carpeta\\
     `APPEND/S`     - añadir la información a un fichero (ya existente)\\

*RESULTADOS*
     `RC` se pone a 10 si no hay ningún mensaje seleccionado o si no
     puede escribirse en el mensaje indicado.

*NOTAS*

*EJEMPLO*
```
         /* Exportar todo el contenido de la carpeta actual */

         MAILEXPORT 'ram:archivo' ALL
```
*FALLOS*

*VÉASE TAMBIÉN*