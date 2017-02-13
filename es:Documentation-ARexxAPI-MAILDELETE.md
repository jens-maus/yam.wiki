
## MAILDELETE
*NOMBRE*
     MailDelete -- Borrar los mensajes seleccionados.

*PLANTILLA*
     ATONCE/S,FORCE/S

*FUNCIÓN*
     Borra los mensajes seleccionados en la carpeta actual.

*ENTRADAS*
     `ATONCE/S`   - borrar los mensajes seleccionados inmediatamente, en lugar de trasladarlos a la carpeta "Borrados"  (V2.0)\\
     `FORCE/S`    - saltarse cualquier requester de confirmación  (V2.0)\\

*RESULTADOS*

*NOTAS*
     El comando no puede borrar ficheros protegidos contra el borrado.

*EJEMPLO*
```
         /* Borrar inmediatamente los mensajes seleccionados */

         MAILDELETE FORCE ATONCE
```
*FALLOS*

*VÉASE TAMBIÉN*