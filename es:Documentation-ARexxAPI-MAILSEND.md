
## MAILSEND
*NOMBRE*
     MailSend -- Enviar los mensajes de la carpeta "Salientes".

*PLANTILLA*
     ALL/S

*FUNCIÓN*
     Envía todos los mensajes de la carpeta "Salientes" o bien sólo
     los que estén seleccionados.

     Los mensajes marcados como "retenidos" no se ven afectados por
     el comando.

*ENTRADAS*
     `ALL/S`   - opcional, forzar el comando a enviar todos los mensajes (V2.0)

*RESULTADOS*
     `RC` se pone a 5 si el sistema no está en línea o si no hay ningún
     mensaje listo para enviar.  (V2.0)

*NOTAS*

*EJEMPLO*

*FALLOS*
     No se daba aviso alguno en caso de haber un problema en el envío.
     Esto fue corregido en la V2.0.

*VÉASE TAMBIÉN*
     [[MAILSENDALL| MAILSENDALL ]]