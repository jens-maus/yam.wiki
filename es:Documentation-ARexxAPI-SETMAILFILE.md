
## SETMAILFILE
*NOMBRE*
     SetMailFile -- Elegir mensaje actual por nombre de fichero.  (V2.0)

*PLANTILLA*
     MAILFILE/A

*FUNCIÓN*
     Elige el mensaje actual en la carpeta actual según el fichero
     donde se encuentra.

*ENTRADAS*
     `MAILFILE/A`   - fichero donde se encuentra el mensaje

*RESULTADOS*
     `RC` se pone a 5 si no se puede encontrar el fichero indicado.

*NOTAS*
     La parte de senda se trunca.  Por ejemplo, si "09193.017" existe
     en la carpeta actual y se hace que el comando elija un falso
     fichero "loquesea:falso/09193.017", el fichero será encontrado
     igualmente.

*EJEMPLO*

*FALLOS*

*VÉASE TAMBIÉN*
     [[SETMAIL| SETMAIL ]]