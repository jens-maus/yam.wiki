
## MAILCOPY
*NOMBRE*
     MailCopy -- Duplicar los mensajes seleccionados.  (V2.0)

*PLANTILLA*
     FOLDER/A

*FUNCIÓN*
     Copia los mensajes seleccionados a la carpeta indicada.

*ENTRADAS*
     `FOLDER/A`   - nombre o número de la carpeta destino; la primera carpeta ocupa la posición 0

*RESULTADOS*
     `RC` se pone a 10 si la carpeta indicada no existe.

*NOTAS*
     Excepto en el fichero que ocupan, las copias son idénticas a los
     originales.

     El comando no presta atención al tipo de carpeta, es decir,
     copiará un mensaje saliente a la carpeta "Entrantes" si se le
     ordena hacerlo.

*EJEMPLO*
```
         /* Copiar los mensajes seleccionados a una carpeta del usuario */

         MAILCOPY Archivo
```
*FALLOS*

*VÉASE TAMBIÉN*