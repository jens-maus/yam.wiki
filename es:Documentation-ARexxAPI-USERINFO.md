
## USERINFO
*NOMBRE*
     UserInfo -- Obtener información sobre el usuario actual.  (V2.0)

*PLANTILLA*
     VAR/K,STEM/K

*FUNCIÓN*
     Devuelve información sobre el usuario que está accediendo a
     YAM en este momento.

*ENTRADAS*
     `VAR/K`    - variable alternativa en la que almacenar los resultados en lugar de RESULT\\
     `STEM/K`   - nombre base usado para los STEMs donde se almacenarán los resultados\\

*RESULTADOS*
     `VAR`            - información devuelta por el comando\\
     `<STEM>USERNAME` - nombre de usuario\\
     `<STEM>EMAIL`    - dirección electrónica de este usuario\\
     `<STEM>REALNAME` - nombre real de este usuario\\
     `<STEM>CONFIG`   - fichero de configuración de este usuario\\
     `<STEM>MAILDIR`  - directorio de correo de este usuario\\
     `<STEM>FOLDERS`   - número total de elementos en la lista de carpetas, excluyendo los nombres de los grupos  (V2.1)\\

*NOTAS*

*EJEMPLO*

*FALLOS*

*VÉASE TAMBIÉN*