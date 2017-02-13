
## MAILCHANGESUBJECT
*NOMBRE*
     MailChangeSubject -- Cambiar el asunto de los mensajes seleccionados. (V2.1)

*PLANTILLA*
     SUBJECT/A

*FUNCIÓN*
     Cambia el asunto de todos los mensajes seleccionados.

*ENTRADAS*
     `SUBJECT/A`   - nuevo asunto (hasta 199 caracteres)

*RESULTADOS*

*NOTAS*
     Si la cadena dada supera los 199 caracteres, simplemente será
     truncada.

*EJEMPLO*
```
     /* Cambiar el asunto de los mensajes seleccionados */

     'MAILCHANGESUBJECT "Éste es el nuevo asunto"'
```
*FALLOS*
     El comando no comprobaba que la cadena no superase la longitud
     máxima permitida, causando un rebosamiento de buffer que llegaba
     a afectar al propio comentario del fichero en disco que contenía
     el mensaje cuando se producía esta situación.  Corregido en YAM
     2.4.

*VÉASE TAMBIÉN*