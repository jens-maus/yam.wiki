
## INFO
*NOMBRE*
     Info -- Obtener información sobre el programa.

*PLANTILLA*
     VAR/K,STEM/K,ITEM/A

*FUNCIÓN*
     Devuelve cierta información sobre el programa.

*ENTRADAS*
     `VAR/K`    - variable alternativa en la que almacenar los resultados en lugar de RESULT  (V2.0)\\
     `STEM/K`   - nombre base usado para los STEMs donde se almacenará la información devuelta  (V2.0)\\
     `ITEM/A`   - elemento del que obtener información; puede ser `TITLE`, `AUTHOR`, `COPYRIGHT`, `DESCRIPTION`, `VERSION`, `BASE` o `SCREEN` (véase el AutoDoc MUI_Application de MUI)\\

*RESULTADOS*
     `VAR`         - información devuelta por el comando\\
     `<STEM>VALUE` - información devuelta por el comando\\

*NOTAS*

*EJEMPLO*

*FALLOS*
     INFO solía producir impactos de Enforcer cuando no se indicaba
     argumento alguno; esto fue corregido en la V2.3.

     El comando no devolvía ningún nombre de pantalla cuando YAM
     estaba iconificado; esto fue corregido en YAM 2.4 para devolver
     el nombre de la pantalla pública por omisión.

*VÉASE TAMBIÉN*