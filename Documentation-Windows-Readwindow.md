
# Read window
This window opens when you choose to read a message.  If you have
enabled multiple windows in the [[Configuration#FixRead| Read configuration ]], then you can have
upto four of them open simultaneously.  The window is laid out as shown:


   Menu bar: [[Menus#FixReadMessage| Message ]]  [[Menus#FixReadNavigation| Navigation ]]  [[Menus#FixReadPgp| PGP ]]  [[Menus#FixReadSettings| Settings ]]
```
  .--------------------------------------------------.  .----------.
  |                    Toolbar                       |  |  status  |
  |__________________________________________________|  |__________|

  .----------------------------------------------------------------.
  |                        Message headers                         |
  |________________________________________________________________| You can
   ________________________________________________________________ <--
  |                                                                | click &
  |                                                                | drag the
  |                                                                | divider
  |                          Message body                          |
  |                                                                |
  |                                                                |
  `----------------------------------------------------------------'
```

[](#FixToolbar)
## Toolbar
          || 1 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Prev)]]|| 2 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Next)]]|| 3 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_PrevThread)]]|| 4 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_NextThread)]]|| || 5 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Display)]]|| 6 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Save)]]|| 7 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Print)]]|| || 8 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Delete)]]|| 9 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Move)]]||10 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Reply)]]||11 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Forward)]]|| ||12 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Spam)]]||

  || Button   ||   Shortcut  ||  Equivalent to menu... ||
  ||1  [[Prev]]      ||P,<left>    ||[[Menus#FixReadNavigationPrev| Navigation/Previous message ]]||
  ||2  [[Next]]      ||N,<right>   ||[[Menus#FixReadNavigationNext| Navigation/Next message ]]||
  ||3  [[PrevThr]]   ||T           ||[[Menus#FixReadNavigationPrevThr| Navigation/Previous message in thread ]]||
  ||4  [[NextThr]]   ||H           ||[[Menus#FixReadNavigationNextThr| Navigation/Next message in thread ]]||
  ||||||||
  ||5  [[Display]]   ||D           ||[[Menus#FixReadMessageDisplay| Message/Attachments/Display... ]]||
  ||6  [[Save]]      ||S           ||[[Menus#FixReadMessageSave| Message/Save... ]]||
  ||7  [[Print]]     ||I           ||[[Menus#FixReadMessagePrint| Message/Print... ]]||
  ||||||||
  ||8  [[Delete]]    ||L,<Del>     ||[[Menus#FixReadMessageDelete| Message/Delete ]]||
  ||9  [[Move]]      ||M           ||[[Menus#FixReadMessageMove| Message/Move... ]]||
  ||10  [[Reply]]     ||R           ||[[Menus#FixReadMessageReply| Message/Reply... ]]||
  ||11.  [[Forward]]   ||W           ||[[Menus#FixReadMessageForward| Message/Forward... ]]||
  ||||||||
  ||12.  [[Spam]]      ||A           ||[[Menus#FixReadMessageStatus| Message/Set status ]]||

Additional features are available by clicking a toolbar button while
holding down a certain qualifier key:

 Shift + [[Prev]]     Displays the previous unread message\\
 Shift + [[Next]]     Displays the next unread message\\
 Shift + [[Delete]]   Immediately deletes the selected messages\\
 Shift + [[Reply]]    Forces a private reply (address in the "From:" field is used)\\
 Shift + [[Forward]]  Bounces the message\\
 Alt   + [[Reply]]    Forces a mailing list reply, using the address in the "Reply-To:" field\\
 Ctrl  + [[Reply]]    Avoids quoting the original message\\
 Ctrl  + [[Forward]]  Avoids forwarding any attachment\\

## Message status
At the top right corner there is a small field in which small icons
appear to display the [[Mainwindow#FixStatus| status ]] of the message (new, read, etc).


## Headers
The amount of information displayed in the list of [[What is e-mail#FixHeader| headers ]] for the
selected message is set in the [[Configuration#FixRead| configuration ]], but can be changed
(temporarily) with the [[Menus#FixReadSettings| Settings ]] menu.  If you want to copy some of the
lines to the clipboard, click and drag with the mouse to highlight the
lines.  The copy operation is automatic and the highlighting disappears.


## Message body
The largest field displays the message body.  Only text can be shown;
for graphics or sounds you must use an [[Configuration#FixMime| external program ]].  Navigation
within the message uses the same keyboard shortcuts as the
[[Writewindow#FixEdit| internal editor ]].  In addition, you can use the spacebar to go forwards
one page and <Backspace> to go back to the previous page.  To copy part
of the message to the clipboard, click and drag with the mouse to
highlight the text; the copy operation is automatic and the
highlighting disappears immediately.

If you double-click an e-mail address, a requester appears to let
you choose between writing a new mail to that address or add/edit that
entry in the address book; if you select the former, a new Write window
opens and the address is automatically pasted into the *To:* header.

A double click on a URL, either *!http://* or *!ftp://*, starts the macro
defined accordingly in the [[Configuration#FixScripts| Scripts configuration ]] with the URL as
parameter (if *OpenURL* is installed, it will be used in place of the macro).
This way you can copy WWW addresses to your web browser with very little
work.