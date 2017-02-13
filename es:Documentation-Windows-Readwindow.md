
# Ventana Lectura
Esta ventana aparece cuando selecciona leer un mensaje. Si tiene activado múltiples
ventanas en la [[Configuration#FixRead| Configuración de Lectura ]], entonces podrá tener
hasta cuatro ventanas abiertas simultáneamente. La ventana se distribuye como se muestra abajo:


   Barra de Menú: [[Menus#FixReadMessage| Mensaje ]]  [[Menus#FixReadNavigation| Navegación ]]  [[Menus#FixReadPgp| PGP ]]  [[Menus#FixReadSettings| Preferencias]]
```
  .--------------------------------------------------.  .----------.
  |              Barra de Herramientas               |  |  Estado  |
  |__________________________________________________|  |__________|

  .----------------------------------------------------------------.
  |                    Cabecera de Mensaje                         |
  |________________________________________________________________| Ud. puede
   ________________________________________________________________ <--
  |                                                                | arrastrar &
  |                                                                | desplazar la 
  |                                                                | divisoria
  |                        Cuerpo del Mensaje                      |
  |                                                                |
  |                                                                |
  `----------------------------------------------------------------'
```

[](#FixToolbar)
## Barra de Herramientas
          || 1 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Prev)]]|| 2 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Next)]]|| 3 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_PrevThread)]]|| 4 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_NextThread)]]|| || 5 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Display)]]|| 6 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Save)]]|| 7 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Print)]]|| || 8 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Delete)]]|| 9 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Move)]]||10 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Reply)]]||11 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Forward)]]|| ||12 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Spam)]]||

  || Botón   ||   Atajo  ||  Equivalencia en menú... ||
  ||1  [[Prev]]      ||P,<left>    ||[[Menus#FixReadNavigation| Navegación/Mensaje Previo]]||
  ||2  [[Prox]]      ||N,<right>   ||[[Menus#FixReadNavigation| Navegación/Mensaje Siguiente]]||
  ||3  [[PrevTem]]   ||T           ||[[Menus#FixReadNavigation| Navegación/Mensaje Previo del tema]]||
  ||4  [[ProxTem]]   ||H           ||[[Menus#FixReadNavigation| Navegación/Mensaje Siguiente del tema]]||
  ||||||||
  ||5  [[Mostrar]]   ||D           ||[[Menus#FixReadMessage| Mensaje/Anexos/Mostrar... ]]||
  ||6  [[Salvar]]      ||S           ||[[Menus#FixReadMessage| Mensaje/Salvar... ]]||
  ||7  [[Imprimir]]     ||I           ||[[Menus#FixReadMessage| Mensaje/Imprimir... ]]||
  ||||||||
  ||8  [[Borrar]]    ||L,<Del>     ||[[Menus#FixReadMessage| Mensaje/Borrar ]]||
  ||9  [[Mover]]      ||M           ||[[Menus#FixReadMessage| Mensaje/Mover... ]]||
  ||10  [[Responder]]     ||R           ||[[Menus#FixReadMessage| Mensaje/Responder... ]]||
  ||11.  [[Reenviar]]   ||W           ||[[Menus#FixReadMessage| Mensaje/Remitir... ]]||
  ||||||||
  ||12.  [[Spam]]      ||A           ||[[Menus#FixReadMessage| Mensaje/Fijar Estado ]]||

Hay opciones adicionales disponibles haciendo click en el botón de la barra de herramientas
a la vez que mantiene una tecla específica de control:

 Shift + [[Prev]]      Muestra el mensaje anterior no leído\\
 Shift + [[Prox]]      Muestra el siguiente mensaje no leído\\
 Shift + [[Borrar]]    Inmediatamente borra los mensajes seleccionados\\
 Shift + [[Responder]] Fuerza una respuesta privada (se utiliza la dirección del campo "De:")\\
 Shift + [[Remitir]]   Remite el mensaje\\
 Alt   + [[Responder]] Fuerza una respuesta a una lista de correo, utilizando la dirección del campo "Responder-A:"\\
 Ctrl  + [[Responder]] Evita comillado del mensaje original\\
 Ctrl  + [[Remitir]]   Evita remitir cualquier anexo\\

## Estado del Mensaje
En la esquina superior derecha hay un pequeño campo con iconos pequeños para mostrar el
[[Mainwindow#FixStatus| estado]] del mensaje (nuevo, leído, etc).


## Cabecera
La cantidad de información mostrada en la lista de [[What is e-mail#FixHeader| cabeceras]] para el
mensaje se define en la [[Configuration#FixRead| configuración]], pero se puede cambiar
(temporalmente) con el menú [[Menus#FixReadSettings| Preferencias]]. Si quiere copiar alguna de las
líneas al portapapeles, haga click con el ratón y arrastrelo para remarcar la línea. La operación de
copia es automática y el remarcado desaparece.


## Cuerpo del Mensaje
El campo más grande que se muestra es el del cuerpo del mensaje. Sólo se puede mostrar texto;
para gráficos o sonido debe utilizar un [[Configuration#FixMime| programa externo]]. Para la Navegación
dentro del mensaje se utilizan los mismos atajos en el teclado que en el [[Window write#FixEdit| editor interno]].
Además, puede utilizar la barra espaciadora para avanzar una página y <Backspace> para retroceder una página.
Para copiar parte del mensaje al portapapeles, haga click y arrastrelo remarcando el texto; la operación de
copia es automática y el remarcado desaparece inmediatamente.

Si hace doble click en la dirección de correo electrónico, aparece una petición que le permite
elegir entre escribir un nuevo correo a esa dirección o añadir/editar la entrada en la libreta
de direcciones; si selecciona la primera, se abre una ventana nueva de Escritura y la dirección
de correo se pega automáticamente en la cabecera en el campo *Para:*.

Un doble click en una URL, o *!http://* o *!ftp://*, inicia la macro definida conforme a la
[[Configuration#FixScripts| configuración de Scripts]] con la URL como parámetro
(si *OpenURL* está instalado, se utilizará en vez de la macro).
De esta forma puede copiar direcciones WWW a su navegador web con el mínimo esfuerzo.