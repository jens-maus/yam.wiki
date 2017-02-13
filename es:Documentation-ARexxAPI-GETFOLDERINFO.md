
## GETFOLDERINFO
*NOMBRE*
     GetFolderInfo -- Obtener información sobre la carpeta actual.

*PLANTILLA*
     VAR/K,STEM/K,ITEM/A

*FUNCIÓN*
     Devuelve información sobre la carpeta actual.

*ENTRADAS*
     `VAR/K`    - variable alternativa en la que insertar los resultados en lugar de RESULT  (V2.0)\\
     `STEM/K`   - nombre base usado por los STEMs donde se almacenará la información devuelta  (V2.0)\\
     `ITEM/A`   - elemento del que obtener información, puede ser

                   `NUM(BER)`   - posición en la lista de carpetas (0 = primera carpeta)\\
                   `NAM(E)`     - nombre de la carpeta tal como aparece en la lista de carpetas\\
                   `MAX`        - número total de mensajes\\
                   `PAT(H)`     - directorio de la carpeta, sin senda (V1.3)\\

*RESULTADOS*
     `VAR`         - información devuelta por el comando\\
     `<STEM>VALUE`  - información devuelta por el comando\\

*NOTAS*
     Este comando fue superado por [[FOLDERINFO| FOLDERINFO ]] en la V2.0+.  No lo
     utilice en nuevos scripts.

*EJEMPLO*
```
     /* Activación códigos de resultado */
     OPTIONS RESULTS

     /* Petición información de 'posición' */
     GETFOLDERINFO NUMBER VAR position
     IF RC ~= 0 THEN EXIT

     /* Petición de información 'nombre' */
     GETFOLDERINFO NAME VAR name
     IF RC ~= 0 THEN EXIT

     /* Petición de información 'max' */
     GETFOLDERINFO MAX VAR total
     IF RC ~= 0 THEN EXIT

     /* Petición de información 'ruta' */
     GETFOLDERINFO PATH VAR path
     IF RC ~= 0 THEN EXIT

     /* Mostrar resultados */
     SAY 'Folder name:    'name
     SAY 'Path:           'path
     SAY 'Place in list:  'position
     SAY 'Total messages: 'total
```
*FALLOS*

*VÉASE TAMBIÉN*
     [[FOLDERINFO| FOLDERINFO ]]