
## READCLOSE
*NOMBRE*
     ReadClose -- Cerrar la ventana de lectura activa.  (V2.0)

*PLANTILLA*

*FUNCIÓN*
     Cierra la ventana designada como activa por [[MAILREAD| MAILREAD ]].

*ENTRADAS*

*RESULTADOS*
     `RC` se pone a 10 si no se ha indicado previamente ninguna ventana
     de lectura como "activa" por medio de [[MAILREAD| MAILREAD ]].

*NOTAS*

*EJEMPLO*

*FALLOS*
     El comando solía actuar a ciegas sobre la primera ventana de
     lectura abierta en un momento dado; esto se cambió en YAM 2.4
     para requerir primero que el comando [[MAILREAD| MAILREAD ]] marque una
     ventana explícitamente como "activa".

*VÉASE TAMBIÉN*
     [[MAILREAD| MAILREAD ]]