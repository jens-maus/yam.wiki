# Referencia - Interfaz ARexx
Con la ayuda de scripts ARexx, puede añadir nuevas funciones a YAM,
o bien hacerle realizar ciertas cosas de forma automática.  YAM ofrece
una serie de comandos (organizados en este manual [[#FixListByName| por nombre ]] y
[[#FixListByFunction| por función ]]) que puede invocar desde el puerto ARexx *YAM*.  Estos
comandos se explican detalladamente a lo largo de los siguientes
capítulos siguiendo este formato:


 NOMBRE::
     El nombre del comando, con una breve descripción de lo que hace,
     y la versión de YAM en la que fue implantado por primera vez en
     caso de no estar presente en YAM 1.0.

 PLANTILLA::
     Argumentos y opciones aceptados por el comando.  La plantilla
     utiliza una serie de caracteres especiales para indicar cada tipo
     particular de argumento que espera el comando, siguiendo el formato
     de plantillas comúnmente utilizado por el AmigaDOS:

          `/A`   El parámetro es imprescindible\\
          `/K`   El parámetro debe ir precedido de la palabra clave\\
          `/N`   Argumento o resultado numérico\\
          `/M`   El argumento o el resultado es una lista de cero o más elementos\\
          `/S`   El parámetro actúa como un interruptor; el interruptor está activado cuando se indica el parámetro.\\

 FUNCIÓN::
     Describe con más detalle lo que hace el comando.

 ENTRADAS::
     Describe detalladamente los parámetros que acepta el comando.
     Tenga cuidado al indicar argumentos que contengan espacios; por
     ejemplo,

          {{{#!arexx
          asunto = 'Hola Mundo'
          'WRITESUBJECT' asunto
          }}}

     no funcionará.  Debe escribirse así:

          {{{#!arexx
          'WRITESUBJECT "'asunto'"'
          }}}

     o también:

          {{{#!arexx
          'WRITESUBJECT "Hola Mundo"'
          }}}

 RESULTADOS::
     Información que hay que esperar recibir del comando.  Los
     comandos pueden devolver resultados de tres formas diferentes;
     veamos estos ejemplos que utilizan el comando FOLDERINFO:

          {{{#!arexx
          FOLDERINFO
            -> RESULT = "0 Entrantes incoming 10 2 4 23030 1"
          }}}

          {{{#!arexx
          FOLDERINFO VAR fi
            -> fi = "0 Entrantes incoming 10 2 4 23030 1"
          }}}

          {{{#!arexx
          FOLDERINFO STEM fi.
            -> fi.number = 0
               fi.name = "Entrantes"
               fi.path = "incoming"
               fi.total = 10
               fi.new = 2
               fi.unread = 4
               fi.size = 23030
               fi.type = 1
            }}}

     Otro ejemplo que devuelve un resultado del tipo `/M`:

          {{{#!arexx
          ADDRFIND STEM encontrado. "Marcel Beck" NAMEONLY
            -> encontrado.alias.count = 2
               encontrado.alias.0 = "Mars"
               encontrado.alias.1 = "mbe"
          }}}

 AVISO::
     Cualquier información importante de la que debe ser consciente
     al utilizar este comando.

 NOTAS::
     Información de interés sobre el funcionamiento del comando.

 EJEMPLO::
     Un fragmento de código ARexx que ilustra el uso correcto del
     comando.

 FALLOS::
     Problemas que son conocidos o que ya han sido rectificados en
     el comando.

 VÉASE TAMBIÉN::
     Enlaces a otros comandos relacionados.

[](#FixListByFunction)
## Lista de todos los comandos ARexx ordenados por función
### Comandos de MUI
 [[ARexxAPI/HELP|HELP]]  - Obtener una lista de los comandos ARexx soportados\\
 [[ARexxAPI/HIDE|HIDE]]  - Iconificar YAM\\
 [[ARexxAPI/INFO|INFO]]  - Obtener información sobre el programa\\
 [[ARexxAPI/QUIT|QUIT]]  - Salir de YAM\\
 [[ARexxAPI/SCREENTOBACK|SCREENTOBACK]]  - Situar la pantalla de YAM detrás de todas las demás\\
 [[ARexxAPI/SCREENTOFRONT|SCREENTOFRONT]]  - Situar la pantalla de YAM en primer término\\
 [[ARexxAPI/SHOW|SHOW]]  - Des-iconificar YAM\\

### Control del listín de direcciones
 [[ARexxAPI/ADDRDELETE|ADDRDELETE]]  - Borrar una ficha del listín de direcciones\\
 [[ARexxAPI/ADDREDIT|ADDREDIT]]  - Editar la ficha actual del listín\\
 [[ARexxAPI/ADDRFIND|ADDRFIND]]  - Buscar fichas en el listín\\
 [[ARexxAPI/ADDRGOTO|ADDRGOTO]]  - Elegir ficha actual del listín\\
 [[ARexxAPI/ADDRINFO|ADDRINFO]]  - Obtener información sobre una ficha del listín\\
 [[ARexxAPI/ADDRLOAD|ADDRLOAD]]  - Cargar un listín desde un fichero\\
 [[ARexxAPI/ADDRNEW|ADDRNEW]]  - Crear una nueva ficha en el listín\\
 [[ARexxAPI/ADDRRESOLVE|ADDRRESOLVE]]  - Expandir un alias o un nombre\\
 [[ARexxAPI/ADDRSAVE|ADDRSAVE]]  - Guardar el listín en un fichero\\

### Control de carpetas
 [[ARexxAPI/FOLDERINFO|FOLDERINFO]]  - Obtener información sobre una carpeta\\
 [[ARexxAPI/GETFOLDERINFO|GETFOLDERINFO]]  - Obtener información sobre la carpeta actual\\
 [[ARexxAPI/MAILFILTER| MAILFILTER]]  - Filtrar los mensajes de la carpeta actual\\
 [[ARexxAPI/MAILUPDATE| MAILUPDATE]]  - Actualizar el índice de la carpeta actual\\
 [[ARexxAPI/NEWMAILFILE|NEWMAILFILE]]  - Obtener un fichero de mensaje sin usar para una carpeta\\

### Control del interfaz gráfico
 [[ARexxAPI/APPBUSY|APPBUSY]]  - Pasar YAM al estado "ocupado"\\
 [[ARexxAPI/APPNOBUSY|APPNOBUSY]]  - Poner fin al estado "ocupado"\\
 [[ARexxAPI/LISTFREEZE|LISTFREEZE]] - \\
 [[ARexxAPI/LISTUNFREEZE|LISTUNFREEZE]] - \\
 [[ARexxAPI/READCLOSE|READCLOSE]]  - Cerrar la ventana de lectura activa\\
 [[ARexxAPI/RESTART|RESTART]] - \\

### Selección de mensajes y carpetas
 [[ARexxAPI/FINDMAIL|FINDMAIL]] - \\
 [[ARexxAPI/GETSELECTED|GETSELECTED]]  - Obtener las posiciones de los mensajes seleccionados\\
 [[ARexxAPI/LISTSELECT|LISTSELECT]]  - Seleccionar mensajes en la carpeta actual\\
 [[ARexxAPI/SETFOLDER|SETFOLDER]]  - Cambiar la carpeta actual\\
 [[ARexxAPI/SETMAIL|SETMAIL]]  - Elegir mensaje actual por posición en la carpeta\\
 [[ARexxAPI/SETMAILFILE|SETMAILFILE]]  - Elegir mensaje actual por nombre de fichero\\

### Manipulación de mensajes
 [[ARexxAPI/GETMAILINFO|GETMAILINFO]]  - Obtener información sobre el mensaje actual\\
 [[ARexxAPI/MAILARCHIVE|MAILARCHIVE]]  - Mover los mensajes seleccionados a otra carpeta\\
 [[ARexxAPI/MAILBOUNCE|MAILBOUNCE]]  - Desviar el mensaje actual\\
 [[ARexxAPI/MAILCHANGESUBJECT|MAILCHANGESUBJECT]]  - Cambiar el asunto de los mensajes seleccionados\\
 [[ARexxAPI/MAILCOPY|MAILCOPY]]  - Duplicar los mensajes seleccionados\\
 [[ARexxAPI/MAILDELETE|MAILDELETE]]  - Borrar los mensajes seleccionados\\
 [[ARexxAPI/MAILEDIT|MAILEDIT]]  - Editar el mensaje actual\\
 [[ARexxAPI/MAILEXPORT|MAILEXPORT]]  - Exportar los mensajes seleccionados a un fichero\\
 [[ARexxAPI/MAILIMPORT|MAILIMPORT]]  - Importar mensajes de un fichero a la carpeta actual\\
 [[ARexxAPI/MAILINFO|MAILINFO]]  - Obtener información sobre un mensaje\\
 [[ARexxAPI/MAILMOVE|MAILMOVE]]  - Mover los mensajes seleccionados a otra carpeta\\
 [[ARexxAPI/MAILREAD|MAILREAD]]  - Leer el mensaje actual\\
 [[ARexxAPI/MAILREPLY|MAILREPLY]]  - Responder a los mensajes seleccionados\\
 [[ARexxAPI/MAILSTATUS|MAILSTATUS]]  - Cambiar el estado de los mensajes seleccionados\\
 [[ARexxAPI/READINFO|READINFO]]  - Obtener información sobre los anexos del mensaje abierto\\
 [[ARexxAPI/READPRINT|READPRINT]]  - Imprimir un anexo\\
 [[ARexxAPI/READSAVE|READSAVE]]  - Guardar un anexo\\
 [[ARexxAPI/SETFLAG|SETFLAG]]  - Definir las banderas PERmanente o VOLátil de un mensaje\\

### Control de la red
 [[ARexxAPI/GETURL|GETURL]]  - Descargar un fichero de la web\\
 [[ARexxAPI/ISONLINE|ISONLINE]]  - Detectar si YAM está recibiendo o enviando correo\\
 [[ARexxAPI/MAILCHECK|MAILCHECK]]  - Recoger el correo nuevo\\
 [[ARexxAPI/MAILSEND|MAILSEND]]  - Enviar los mensajes de la carpeta "Salientes"\\
 [[ARexxAPI/MAILSENDALL|MAILSENDALL]]  - Enviar todos los mensajes de la carpeta "Salientes"\\

### Información sobre el usuario
 [[ARexxAPI/GETCONFIGINFO|GETCONFIGINFO]]  - Obtener información sobre el usuario actual\\
 [[ARexxAPI/REQUEST|REQUEST]]  - Pedir una decisión al usuario\\
 [[ARexxAPI/REQUESTFILE|REQUESTFILE ]] - \\
 [[ARexxAPI/REQUESTFOLDER|REQUESTFOLDER]]  - Pedir al usuario que elija una carpeta\\
 [[ARexxAPI/REQUESTSTRING|REQUESTSTRING]]  - Pedir al usuario que teclee una cadena\\
 [[ARexxAPI/USERINFO|USERINFO]]  - Obtener información sobre el usuario actual\\

### Nuevo mensaje
 [[ARexxAPI/MAILFORWARD|MAILFORWARD]]  - Reenviar los mensajes seleccionados\\
 [[ARexxAPI/MAILWRITE|MAILWRITE]]  - Escribir un nuevo mensaje\\
 [[ARexxAPI/WRITEATTACH|WRITEATTACH]]  - Añadir un fichero a un nuevo mensaje\\
 [[ARexxAPI/WRITEBCC|WRITEBCC]]  - Editar la cabecera "BCC:" de un nuevo mensaje\\
 [[ARexxAPI/WRITECC|WRITECC]]  - Editar la cabecera "CC:" de un nuevo mensaje\\
 [[ARexxAPI/WRITEEDITOR|WRITEEDITOR]]  - Pasar un comando ARexx al editor interno\\
 [[ARexxAPI/WRITEFROM|WRITEFROM]]  - Editar la cabecera "From:" de un nuevo mensaje\\
 [[ARexxAPI/WRITEIDENTITY|WRITEIDENTITY]] - \\
 [[ARexxAPI/WRITELETTER|WRITELETTER]]  - Cargar un fichero de texto en el editor interno\\
 [[ARexxAPI/WRITEMAILTO|WRITEMAILTO]]  - Editar la cabecera "To:" de un nuevo mensaje\\
 [[ARexxAPI/WRITEOPTIONS|WRITEOPTIONS]]  - Definir las opciones de un nuevo mensaje\\
 [[ARexxAPI/WRITEQUEUE|WRITEQUEUE]]  - Colocar el nuevo mensaje en la cola de mensajes salientes\\
 [[ARexxAPI/WRITEREPLYTO|WRITEREPLYTO]]  - Editar la cabecera "Reply-To:" de un nuevo mensaje\\
 [[ARexxAPI/WRITESEND|WRITESEND]]  - Enviar el nuevo mensaje\\
 [[ARexxAPI/WRITESUBJECT|WRITESUBJECT]]  - Editar el asunto del nuevo mensaje\\
 [[ARexxAPI/WRITETO|WRITETO]]  - Editar la cabecera "To:" de un nuevo mensaje\\

[](#FixListByName)
## Lista alfabética de todos los comandos ARexx
 [[ARexxAPI/ADDRDELETE|ADDRDELETE]]  - Borrar una ficha del listín de direcciones\\
 [[ARexxAPI/ADDREDIT|ADDREDIT]]  - Editar la ficha actual del listín\\
 [[ARexxAPI/ADDRFIND|ADDRFIND]]  - Buscar fichas en el listín\\
 [[ARexxAPI/ADDRGOTO|ADDRGOTO]]  - Elegir ficha actual del listín\\
 [[ARexxAPI/ADDRINFO|ADDRINFO]]  - Obtener información sobre una ficha del listín\\
 [[ARexxAPI/ADDRLOAD|ADDRLOAD]]  - Cargar un listín desde un fichero\\
 [[ARexxAPI/ADDRNEW|ADDRNEW]]  - Crear una nueva ficha en el listín\\
 [[ARexxAPI/ADDRRESOLVE|ADDRRESOLVE]]  - Expandir un alias o un nombre\\
 [[ARexxAPI/ADDRSAVE|ADDRSAVE]]  - Guardar el listín en un fichero\\
 [[ARexxAPI/APPBUSY|APPBUSY]]  - Pasar YAM al estado "ocupado"\\
 [[ARexxAPI/APPNOBUSY|APPNOBUSY]]  - Poner fin al estado "ocupado"\\
 [[ARexxAPI/FINDMAIL|FINDMAIL]] - \\
 [[ARexxAPI/FLUSHINDEXES|FLUSHINDEXES]] - \\ 
 [[ARexxAPI/FOLDERINFO|FOLDERINFO]]  - Obtener información sobre una carpeta\\
 [[ARexxAPI/GETCONFIGINFO|GETCONFIGINFO]]  - Obtener información sobre el usuario actual\\
 [[ARexxAPI/GETFOLDERINFO|GETFOLDERINFO]]  - Obtener información sobre la carpeta actual\\
 [[ARexxAPI/GETMAILINFO|GETMAILINFO]]  - Obtener información sobre el mensaje actual\\
 [[ARexxAPI/GETSELECTED|GETSELECTED]]  - Obtener las posiciones de los mensajes seleccionados\\
 [[ARexxAPI/GETURL|GETURL]]  - Descargar un fichero de la web\\
 [[ARexxAPI/HELP|HELP]]  - Obtener una lista de los comandos ARexx soportados\\
 [[ARexxAPI/HIDE|HIDE]]  - Iconificar YAM\\
 [[ARexxAPI/INFO|INFO]]  - Obtener información sobre el programa\\
 [[ARexxAPI/ISONLINE|ISONLINE]]  - Detectar si YAM está recibiendo o enviando correo\\
 [[ARexxAPI/LISTFREEZE|LISTFREEZE]] - \\
 [[ARexxAPI/LISTSELECT|LISTSELECT]]  - Seleccionar mensajes en la carpeta actual\\
 [[ARexxAPI/LISTUNFREEZE|LISTUNFREEZE]] - \\
 [[ARexxAPI/MAILARCHIVE|MAILARCHIVE]]  - Mover los mensajes seleccionados a otra carpeta\\
 [[ARexxAPI/MAILBOUNCE|MAILBOUNCE]]  - Desviar el mensaje actual\\
 [[ARexxAPI/MAILCHANGESUBJECT|MAILCHANGESUBJECT]]  - Cambiar el asunto de los mensajes seleccionados\\
 [[ARexxAPI/MAILCHECK|MAILCHECK]]  - Recoger el correo nuevo\\
 [[ARexxAPI/MAILCOPY|MAILCOPY]]  - Duplicar los mensajes seleccionados\\
 [[ARexxAPI/MAILDELETE|MAILDELETE]]  - Borrar los mensajes seleccionados\\
 [[ARexxAPI/MAILEDIT|MAILEDIT]]  - Editar el mensaje actual\\
 [[ARexxAPI/MAILEXPORT|MAILEXPORT]]  - Exportar los mensajes seleccionados a un fichero\\
 [[ARexxAPI/MAILFILTER|MAILFILTER]]  - Filtrar los mensajes de la carpeta actual\\
 [[ARexxAPI/MAILFORWARD|MAILFORWARD]]  - Reenviar los mensajes seleccionados\\
 [[ARexxAPI/MAILIMPORT|MAILIMPORT]]  - Importar mensajes de un fichero a la carpeta actual\\
 [[ARexxAPI/MAILINFO|MAILINFO]]  - Obtener información sobre un mensaje\\
 [[ARexxAPI/MAILMOVE|MAILMOVE]]  - Mover los mensajes seleccionados a otra carpeta\\
 [[ARexxAPI/MAILREAD|MAILREAD]]  - Leer el mensaje actual\\
 [[ARexxAPI/MAILREPLY|MAILREPLY]]  - Responder a los mensajes seleccionados\\
 [[ARexxAPI/MAILSEND|MAILSEND]]  - Enviar los mensajes de la carpeta "Salientes"\\
 [[ARexxAPI/MAILSENDALL|MAILSENDALL]]  - Enviar todos los mensajes de la carpeta "Salientes"\\
 [[ARexxAPI/MAILSTATUS|MAILSTATUS]]  - Cambiar el estado de los mensajes seleccionados\\
 [[ARexxAPI/MAILUPDATE|MAILUPDATE]]  - Actualizar el índice de la carpeta actual\\
 [[ARexxAPI/MAILWRITE|MAILWRITE]]  - Escribir un nuevo mensaje\\
 [[ARexxAPI/NEWMAILFILE|NEWMAILFILE]]  - Obtener un fichero de mensaje sin usar para una carpeta\\
 [[ARexxAPI/QUIT|QUIT]]  - Salir de YAM\\
 [[ARexxAPI/READCLOSE|READCLOSE]]  - Cerrar la ventana de lectura activa\\
 [[ARexxAPI/READINFO|READINFO]]  - Obtener información sobre los anexos del mensaje abierto\\
 [[ARexxAPI/READPRINT|READPRINT]]  - Imprimir un anexo\\
 [[ARexxAPI/READSAVE|READSAVE]]  - Guardar un anexo\\
 [[ARexxAPI/REQUEST|REQUEST]]  - Pedir una decisión al usuario\\
 [[ARexxAPI/REQUESTFILE|REQUESTFILE]] - \\
 [[ARexxAPI/REQUESTFOLDER|REQUESTFOLDER]]  - Pedir al usuario que elija una carpeta\\
 [[ARexxAPI/REQUESTSTRING|REQUESTSTRING]]  - Pedir al usuario que teclee una cadena\\
 [[ARexxAPI/RESTART|RESTART]] - \\
 [[ARexxAPI/SCREENTOBACK|SCREENTOBACK]]  - Situar la pantalla de YAM detrás de todas las demás\\
 [[ARexxAPI/SCREENTOFRONT|SCREENTOFRONT]]  - Situar la pantalla de YAM en primer término\\
 [[ARexxAPI/SETFLAG|SETFLAG]]  - Definir las banderas PERmanente o VOLátil de un mensaje\\
 [[ARexxAPI/SETFOLDER|SETFOLDER]]  - Cambiar la carpeta actual\\
 [[ARexxAPI/SETMAIL|SETMAIL]]  - Elegir mensaje actual por posición en la carpeta\\
 [[ARexxAPI/SETMAILFILE|SETMAILFILE]]  - Elegir mensaje actual por nombre de fichero\\
 [[ARexxAPI/SHOW|SHOW]]  - Des-iconificar YAM\\
 [[ARexxAPI/USERINFO|USERINFO]]  - Obtener información sobre el usuario actual\\
 [[ARexxAPI/WRITEATTACH|WRITEATTACH]]  - Añadir un fichero a un nuevo mensaje\\
 [[ARexxAPI/WRITEBCC|WRITEBCC]]  - Editar la cabecera "BCC:" de un nuevo mensaje\\
 [[ARexxAPI/WRITECC|WRITECC]]  - Editar la cabecera "CC:" de un nuevo mensaje\\
 [[ARexxAPI/WRITEEDITOR|WRITEEDITOR]]  - Pasar un comando ARexx al editor interno\\
 [[ARexxAPI/WRITEFROM|WRITEFROM]]  - Editar la cabecera "From:" de un nuevo mensaje\\
 [[ARexxAPI/WRITEIDENTITY|WRITEIDENTITY]] - \\
 [[ARexxAPI/WRITELETTER|WRITELETTER]]  - Cargar un fichero de texto en el editor interno\\
 [[ARexxAPI/WRITEMAILTO|WRITEMAILTO]]  - Editar la cabecera "To:" de un nuevo mensaje\\
 [[ARexxAPI/WRITEOPTIONS|WRITEOPTIONS]]  - Definir las opciones de un nuevo mensaje\\
 [[ARexxAPI/WRITEQUEUE|WRITEQUEUE]]  - Colocar el nuevo mensaje en la cola de mensajes salientes\\
 [[ARexxAPI/WRITEREPLYTO|WRITEREPLYTO]]  - Editar la cabecera "Reply-To:" de un nuevo mensaje\\
 [[ARexxAPI/WRITESEND|WRITESEND]]  - Enviar el nuevo mensaje\\
 [[ARexxAPI/WRITESUBJECT|WRITESUBJECT]]  - Editar el asunto del nuevo mensaje\\
 [[ARexxAPI/WRITETO|WRITETO]]  - Editar la cabecera "To:" de un nuevo mensaje\\