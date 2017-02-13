
## LISTSELECT
*NOMBRE*
     ListSelect -- Seleccionar mensajes en la carpeta actual.  (V2.0)

*PLANTILLA*
     MODE/A

*FUNCIÓN*
     Selecciona o de-selecciona mensajes en la carpeta actual.

*ENTRADAS*
     `MODE/A`   - puede ser `N` (ninguno),`A` (todos), `T` (invertir selección) o un valor numérico para añadir a la selección el mensaje que ocupa esa posición en la carpeta, donde 0 alude al primer mensaje de la misma.

*RESULTADOS*

*NOTAS*
     Si bien 'LISTSELECT N' de-seleccionará todos los mensajes de la
     carpeta, el mensaje *actual* sigue siendo el que es, y a todos los
     efectos seguirá siendo considerado como tal por los comandos que
     operan sobre los mensajes seleccionados, como es el caso de
     [[GETSELECTED| GETSELECTED ]].

*EJEMPLO*

*FALLOS*

*VÉASE TAMBIÉN*