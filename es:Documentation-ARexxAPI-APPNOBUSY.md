
## APPNOBUSY
*NOMBRE*
     AppNoBusy -- Poner fin al estado "ocupado".  (V2.0)

*PLANTILLA*

*FUNCIÓN*
     Pone fin al estado "ocupado" invocado por [[APPBUSY| APPBUSY ]].

*ENTRADAS*

*RESULTADOS*
     `RC` se pone a 1 si YAM está todavía ocupado.

*NOTAS*
     YAM 2.4 introdujo el concepto de "niveles de ocupación", lo que
     significa que si [[ARexx API/APPBUSY| APPBUSY ]] fue llamado varias veces seguidas,
     deberá hacerse el mismo número de llamadas a AppNoBusy para que
     la aplicación de vuelva a su estado normal.

     AppNoBusy es un comando "seguro", es decir, puede llamarse aunque
     la aplicación no esté ocupada en ese momento, y no se producirá
     error alguno.

*EJEMPLO*

*FALLOS*

*VÉASE TAMBIÉN*
     [[APPBUSY| APPBUSY ]]