# Reference - ARexx interface
With the help of ARexx scripts, you can add new functions to YAM or let it do things automatically.\\
YAM offers a set of commands (listed in this documentation both [[#FixListByName|by name]] and [[#FixListByFunction|by function]]) which can be called through the *YAM* ARexx port.  They are explained along the following
subchapters using the following format:

 NAME::
   The name of the command, a short description of what it does and the YAM version where the command was implemented.

 TEMPLATE::
   Arguments and options accepted by the command. The template uses special characters that indicate the particular type of argument expected, following the AmigaDOS template style:

   `/A` The parameter is compulsory\\
   `/K` The parameter must be preceeded by the keyword\\
   `/N` Numerical argument or result\\
   `/M` Argument or result is a list of zero or more elements\\
   `/S`  The parameter works as a switch; the switch is in use when the parameter is given\\

 FUNCTION::
   Describes what the command will do.

 INPUTS::
   Describes in detail the parameters accepted by the command.
   Be careful when passing arguments containing spaces; for instance,

   {{{#!arexx
   sub = 'Hello World'
   'WRITESUBJECT' sub
   }}}
          
   won't work. It must be written as

   {{{#!arexx
   'WRITESUBJECT "'sub'"'
   }}}

   or

   {{{#!arexx
   'WRITESUBJECT "Hello World"'
   }}}

   Please note that because of the internal use of the ReadArgs() function, the ARexx Host requires to escape certain special characters like a newline (0x0a) or escape character (0x1b) if you want to have it included in your final string or otherwise it is stripped by the ReadArgs() function.

   This means that you have to use the following escape sequences in your provided strings:

   `*N` substitutes to 0x0a (newline \n) \\
   `*E` substitutes to 0x1b (escape)\\
   `**` substitutes to *\\
   `*"` substitutes to "\\

   For example the following command would write a string to a texteditor containing a newline:

   {{{#!arexx
    'WRITEEDITOR "TEXT Hello Joe,*N I would like to meet you."'
   }}}

   If a parameter represents a file name you should keep in mind that file names on AmigaOS might contain spaces or other special characters which will cause ARexx to treat the name as multiple words instead of a single word. Hence a file name should *always* be surrounded by quotes, no matter if it contains spaces or not. Scripts can very easily be tested for this case by letting them handle a file in the Amiga RAM disk, i.e. "RAM Disk:/foo/bar".

 RETURNS::
   Returned info to be expected from the command.  Commands may return results in three different kinds; let's look at these examples which use the FOLDERINFO command:

   {{{#!arexx
   FOLDERINFO
   -> RESULT = "0 Incoming incoming 10 2 4 23030 1"
   }}}

   {{{#!arexx
   FOLDERINFO VAR fi
   -> fi = "0 Incoming incoming 10 2 4 23030 1"
   }}}

   {{{#!arexx
   FOLDERINFO STEM fi.
   -> fi.number = 0
      fi.name = "Incoming"
      fi.path = "incoming"
      fi.total = 10
      fi.new = 2
      fi.unread = 4
      fi.size = 23030
      fi.type = 1
   }}}

   Another example which returns a result of type `/M`:

   {{{#!arexx
   ADDRFIND STEM found. "Marcel Beck" NAMEONLY
   -> found.alias.count = 2
      found.alias.0 = "Mars"
      found.alias.1 = "mbe"
    }}}

   *IMPORTANT NOTE:* Always check the RC return code after the command execution before examining any further returned variables (e.g. as part of a STEM variable). Additional variables will only be set for successfully executed commands which return zero (0) in RC. A failed command execution (`RC != 0`) will leave these variables in an uninitialized state which could potentially lead to undesired results.

 WARNING::
     Any sort of vital information you should be aware of when using this command.

 NOTES::
     Various notes about the command.

 EXAMPLE::
     A fragment of ARexx code to illustrate the usage of the command.

 BUGS::
     Problems that are known or have already been fixed with this command.

 SEE ALSO::
     Links to other related commands.

[](#FixListByFunction)
## Grouped Function List
### Commands supplied by MUI
 [[ARexxAPI/HELP|HELP]] - Return a list of all the supported ARexx commands\\
 [[ARexxAPI/HIDE|HIDE]]  - Iconify YAM\\
 [[ARexxAPI/INFO| INFO]]  - Return information about the program\\
 [[ARexxAPI/QUIT| QUIT]]  - Terminate YAM\\
 [[ARexxAPI/SCREENTOBACK| SCREENTOBACK]]  - Bring the YAM screen to the background\\
 [[ARexxAPI/SCREENTOFRONT| SCREENTOFRONT]]  - Bring the YAM screen to the foreground\\
 [[ARexxAPI/SHOW| SHOW]]  - Uniconify YAM\\

### Address book handling
 [[ARexxAPI/ADDRDELETE| ADDRDELETE]]  - Remove an entry from the address book\\
 [[ARexxAPI/ADDREDIT|ADDREDIT]]  - Fill the fields of the current address book entry\\
 [[ARexxAPI/ADDRFIND|ADDRFIND]]  - Search the address book for one or more entries\\
 [[ARexxAPI/ADDRGOTO|ADDRGOTO]]  - Select an address book entry by alias\\
 [[ARexxAPI/ADDRINFO|ADDRINFO]]  - Return information about an entry referred by alias\\
 [[ARexxAPI/ADDRLOAD|ADDRLOAD]]  - Load an address book by filename\\
 [[ARexxAPI/ADDRNEW|ADDRNEW]]  - Create a new entry in the address book\\
 [[ARexxAPI/ADDRRESOLVE|ADDRRESOLVE]]  - Resolve an alias or name\\
 [[ARexxAPI/ADDRSAVE|ADDRSAVE]]  - Save the address book under a given filename\\

### Folder wide operations
 [[ARexxAPI/FLUSHINDEXES|FLUSHINDEXES]]  - Flush the index of all folders\\
 [[ARexxAPI/FOLDERINFO|FOLDERINFO]]  - Return information about a given folder\\
 [[ARexxAPI/GETFOLDERINFO|GETFOLDERINFO]]  - Return information about the current folder\\
 [[ARexxAPI/MAILFILTER|MAILFILTER]]  - Filter messages in the current folder\\
 [[ARexxAPI/MAILUPDATE|MAILUPDATE]]  - Update the index of the current folder\\
 [[ARexxAPI/NEWMAILFILE|NEWMAILFILE]]  - Return a free message slot for a given folder\\

### GUI handling
 [[ARexxAPI/APPBUSY|APPBUSY]]  - Switch YAM to busy mode\\
 [[ARexxAPI/APPNOBUSY|APPNOBUSY]]  - Bring YAM out of busy mode\\
 [[ARexxAPI/LISTFREEZE|LISTFREEZE]]  - Forbid graphical updates to a list\\
 [[ARexxAPI/LISTUNFREEZE|LISTUNFREEZE]]  - Permit graphical updates to a list\\
 [[ARexxAPI/READCLOSE|READCLOSE]]  - Close the active Read window\\
 [[ARexxAPI/RESTART|RESTART]]  - Restart YAM\\

### Message/Folder selection
 [[ARexxAPI/FINDMAIL|FINDMAIL]] - Find a mail in all folders given a MessageID\\
 [[ARexxAPI/GETSELECTED|GETSELECTED]]  - Get the position of the messages selected in the current folder\\
 [[ARexxAPI/LISTSELECT|LISTSELECT]]  - Select messages in the current folder\\
 [[ARexxAPI/SETFOLDER|SETFOLDER]]  - Select the current folder\\
 [[ARexxAPI/SETMAIL|SETMAIL]]  - Select the current message in the current folder by number\\
 [[ARexxAPI/SETMAILFILE|SETMAILFILE]]  - Select the current message in the current folder by filename\\

### Message manipulation
 [[ARexxAPI/GETMAILINFO|GETMAILINFO]]  - Return information about the active message\\
 [[ARexxAPI/MAILARCHIVE|MAILARCHIVE]]  - Move the selected messages to another folder\\
 [[ARexxAPI/MAILBOUNCE|MAILBOUNCE]]  - Bounce the current message\\
 [[ARexxAPI/MAILCHANGESUBJECT|MAILCHANGESUBJECT]]  - Change the subject of the selected message(s)\\
 [[ARexxAPI/MAILCOPY|MAILCOPY]]  - Duplicate the selected message(s)\\
 [[ARexxAPI/MAILDELETE|MAILDELETE]]  - Delete the selected message(s)\\
 [[ARexxAPI/MAILEDIT|MAILEDIT]]  - Edit the current message\\
 [[ARexxAPI/MAILEXPORT|MAILEXPORT]]  - Export the selected message(s) into a file\\
 [[ARexxAPI/MAILIMPORT|MAILIMPORT]]  - Import messages from a file into the current folder\\
 [[ARexxAPI/MAILINFO|MAILINFO]]  - Return information about a given message\\
 [[ARexxAPI/MAILMOVE|MAILMOVE]]  - Move the selected messages to another folder\\
 [[ARexxAPI/MAILREAD|MAILREAD]]  - Read the current message\\
 [[ARexxAPI/MAILREPLY|MAILREPLY]]  - Reply the currently selected messages\\
 [[ARexxAPI/MAILSTATUS|MAILSTATUS]]  - Change the status of the selected message(s)\\
 [[ARexxAPI/READINFO|READINFO]]  - Get info about the attachments in the message being read\\
 [[ARexxAPI/READPRINT|READPRINT]]  - Print an attachment\\
 [[ARexxAPI/READSAVE|READSAVE]]  - Save an attachment\\
 [[ARexxAPI/SETFLAG|SETFLAG]]  - Set the PERmanent or VOLatile flag of a message\\

### Network related
 [[ARexxAPI/GETURL|GETURL]]  - Download a file from the WWW based on a given URL\\
 [[ARexxAPI/ISONLINE|ISONLINE]]  - Detect whether YAM is currently transfering email\\
 [[ARexxAPI/MAILCHECK|MAILCHECK]]  - Download new email\\
 [[ARexxAPI/MAILSEND|MAILSEND]]  - Send the messages in the *Outgoing* folder\\
 [[ARexxAPI/MAILSENDALL|MAILSENDALL]]  - Send all the messages in the *Outgoing* folder\\

### Request info from user
 [[ARexxAPI/GETCONFIGINFO|GETCONFIGINFO]]  - Return information about the current user\\
 [[ARexxAPI/REQUEST|REQUEST]]  - Request a choice from the user\\
 [[ARexxAPI/REQUESTFILE|REQUESTFILE]]  - Request the user to select a file\\
 [[ARexxAPI/REQUESTFOLDER|REQUESTFOLDER]]  - Request the user to select a folder\\
 [[ARexxAPI/REQUESTSTRING|REQUESTSTRING]]  - Request the user for a string\\
 [[ARexxAPI/USERINFO|USERINFO]]  - Return information about the current user\\

### Writing new email
 [[ARexxAPI/MAILFORWARD| MAILFORWARD]]  - Forward the selected messages\\
 [[ARexxAPI/MAILWRITE|MAILWRITE]]  - Open a new Write window to compose a new mail\\
 [[ARexxAPI/WRITEATTACH|WRITEATTACH]]  - Attach a file to a new message\\
 [[ARexxAPI/WRITEBCC|WRITEBCC]]  - Fill the BCC: header of a new message\\
 [[ARexxAPI/WRITECC|WRITECC]]  - Fill the CC: header of a new message\\
 [[ARexxAPI/WRITEEDITOR|WRITEEDITOR]]  - Pass an ARexx command to the internal editor\\
 [[ARexxAPI/WRITEFROM|WRITEFROM]]  - Fill the FROM: header of a new message\\
 [[ARexxAPI/WRITEIDENTITY|WRITEIDENTITY]] - Choose the user identity to be used when composing a new mail\\
 [[ARexxAPI/WRITELETTER|WRITELETTER]]  - Load a file into the internal text editor\\
 [[ARexxAPI/WRITEMAILTO|WRITEMAILTO]]  - Fill the TO: header of a new message\\
 [[ARexxAPI/WRITEOPTIONS|WRITEOPTIONS]]  - Set the options of a new message\\
 [[ARexxAPI/WRITEQUEUE|WRITEQUEUE]]  - Move a new message to the *Outgoing* queue\\
 [[ARexxAPI/WRITEREPLYTO|WRITEREPLYTO]]  - Fill the REPLY-TO: header of a new message\\
 [[ARexxAPI/WRITESEND|WRITESEND]]  - Send a new message\\
 [[ARexxAPI/WRITESUBJECT|WRITESUBJECT]]  - Fill the SUBJECT: header of a new message\\
 [[ARexxAPI/WRITETO|WRITETO]]  - Fill the TO: header of a new message\\

[](#FixListByName)
## Alphabetical Function List
 [[ARexxAPI/ADDRDELETE|ADDRDELETE]]  - Remove an entry from the address book\\
 [[ARexxAPI/ADDREDIT|ADDREDIT]]  - Fill the fields of the current address book entry\\
 [[ARexxAPI/ADDRFIND|ADDRFIND]]  - Search the address book for one or more entries\\
 [[ARexxAPI/ADDRGOTO|ADDRGOTO]]  - Select an address book entry by alias\\
 [[ARexxAPI/ADDRINFO|ADDRINFO]]  - Return information about an entry referred by alias\\
 [[ARexxAPI/ADDRLOAD|ADDRLOAD]]  - Load an address book by filename\\
 [[ARexxAPI/ADDRNEW|ADDRNEW]]  - Create a new entry in the address book\\
 [[ARexxAPI/ADDRRESOLVE|ADDRRESOLVE]]  - Resolve an alias or name\\
 [[ARexxAPI/ADDRSAVE|ADDRSAVE]]  - Save the address book under a given filename\\
 [[ARexxAPI/APPBUSY|APPBUSY]]  - Switch YAM to busy mode\\
 [[ARexxAPI/APPNOBUSY|APPNOBUSY]]  - Bring YAM out of busy mode\\
 [[ARexxAPI/FINDMAIL|FINDMAIL]] -  Find a mail in all folders given a MessageID\\
 [[ARexxAPI/FLUSHINDEXES|FLUSHINDEXES]]  - Flush the index of all folders\\
 [[ARexxAPI/FOLDERINFO|FOLDERINFO]]  - Return information about a given folder\\
 [[ARexxAPI/GETCONFIGINFO|GETCONFIGINFO]]  - Return information about the current user\\
 [[ARexxAPI/GETFOLDERINFO|GETFOLDERINFO]]  - Return information about the current folder\\
 [[ARexxAPI/GETMAILINFO|GETMAILINFO]]  - Return information about the active message\\
 [[ARexxAPI/GETSELECTED|GETSELECTED]]  - Get the position of the messages selected in the current folder\\
 [[ARexxAPI/GETURL|GETURL]]  - Download a file from the WWW based on a given URL\\
 [[ARexxAPI/HELP|HELP]]  - Return a list of all the supported ARexx commands\\
 [[ARexxAPI/HIDE|HIDE]]  - Iconify YAM\\
 [[ARexxAPI/INFO|INFO]]  - Return information about the program\\
 [[ARexxAPI/ISONLINE|ISONLINE]]  - Detect whether YAM is currently transfering email\\
 [[ARexxAPI/LISTFREEZE|LISTFREEZE]]  - Forbid graphical updates to a list\\
 [[ARexxAPI/LISTSELECT|LISTSELECT]]  - Select messages in the current folder\\
 [[ARexxAPI/LISTUNFREEZE|LISTUNFREEZE]]  - Permit graphical updates to a list\\
 [[ARexxAPI/MAILARCHIVE|MAILARCHIVE]]  - Move the selected messages to another folder\\
 [[ARexxAPI/MAILBOUNCE|MAILBOUNCE]]  - Bounce the current message\\
 [[ARexxAPI/MAILCHANGESUBJECT|MAILCHANGESUBJECT]]  - Change the subject of the selected message(s)\\
 [[ARexxAPI/MAILCHECK|MAILCHECK]]  - Download new email\\
 [[ARexxAPI/MAILCOPY|MAILCOPY]]  - Duplicate the selected message(s)\\
 [[ARexxAPI/MAILDELETE|MAILDELETE]]  - Delete the selected message(s)\\
 [[ARexxAPI/MAILEDIT|MAILEDIT]]  - Edit the current message\\
 [[ARexxAPI/MAILEXPORT|MAILEXPORT]]  - Export the selected message(s) into a file\\
 [[ARexxAPI/MAILFILTER|MAILFILTER]]  - Filter messages in the current folder\\
 [[ARexxAPI/MAILFORWARD|MAILFORWARD]]  - Forward the selected messages\\
 [[ARexxAPI/MAILIMPORT|MAILIMPORT]]  - Import messages from a file into the current folder\\
 [[ARexxAPI/MAILINFO|MAILINFO]]  - Return information about a given message\\
 [[ARexxAPI/MAILMOVE|MAILMOVE]]  - Move the selected messages to another folder\\
 [[ARexxAPI/MAILREAD|MAILREAD]]  - Read the current message\\
 [[ARexxAPI/MAILREPLY|MAILREPLY]]  - Reply the currently selected messages\\
 [[ARexxAPI/MAILSEND|MAILSEND]]  - Send the messages in the *Outgoing* folder\\
 [[ARexxAPI/MAILSENDALL|MAILSENDALL]]  - Send all the messages in the *Outgoing* folder\\
 [[ARexxAPI/MAILSTATUS|MAILSTATUS]]  - Change the status of the selected message(s)\\
 [[ARexxAPI/MAILUPDATE|MAILUPDATE]]  - Update the index of the current folder\\
 [[ARexxAPI/MAILWRITE|MAILWRITE]]  - Open a new Write window to compose a new mail\\
 [[ARexxAPI/NEWMAILFILE|NEWMAILFILE]]  - Return a free message slot for a given folder\\
 [[ARexxAPI/QUIT|QUIT]]  - Terminate YAM\\
 [[ARexxAPI/READCLOSE|READCLOSE]]  - Close the active Read window\\
 [[ARexxAPI/READINFO|READINFO]] - Get info about the attachments in the message being read\\
 [[ARexxAPI/READPRINT|READPRINT]]  - Print an attachment\\
 [[ARexxAPI/READSAVE|READSAVE]]  - Save an attachment\\
 [[ARexxAPI/REQUEST|REQUEST]]  - Request a choice from the user\\
 [[ARexxAPI/REQUESTFILE|REQUESTFILE]]  - Request the user to select a file\\
 [[ARexxAPI/REQUESTFOLDER|REQUESTFOLDER]]  - Request the user to select a folder\\
 [[ARexxAPI/REQUESTSTRING|REQUESTSTRING]]  - Request the user for a string\\
 [[ARexxAPI/RESTART|RESTART]]  - Restart YAM\\
 [[ARexxAPI/SCREENTOBACK|SCREENTOBACK]]  - Bring the YAM screen to the background\\
 [[ARexxAPI/SCREENTOFRONT|SCREENTOFRONT]]  - Bring the YAM screen to the foreground\\
 [[ARexxAPI/SETFLAG|SETFLAG]]  - Set the PERmanent or VOLatile flag of a message\\
 [[ARexxAPI/SETFOLDER|SETFOLDER]]  - Select the current folder\\
 [[ARexxAPI/SETMAIL|SETMAIL]]  - Select the current message in the current folder by number\\
 [[ARexxAPI/SETMAILFILE|SETMAILFILE]]  - Select the current message in the current folder by filename\\
 [[ARexxAPI/SHOW|SHOW]]  - Uniconify YAM\\
 [[ARexxAPI/USERINFO|USERINFO]]  - Return information about the current user\\
 [[ARexxAPI/WRITEATTACH|WRITEATTACH]]  - Attach a file to a new message\\
 [[ARexxAPI/WRITEBCC|WRITEBCC]]  - Fill the BCC: header of a new message\\
 [[ARexxAPI/WRITECC|WRITECC]]  - Fill the CC: header of a new message\\
 [[ARexxAPI/WRITEEDITOR|WRITEEDITOR]]  - Pass an ARexx command to the internal editor\\
 [[ARexxAPI/WRITEFROM|WRITEFROM]]  - Fill the FROM: header of a new message\\
 [[ARexxAPI/WRITEIDENTITY|WRITEIDENTITY]] - Choose the user identity to be used when composing a new mail \\
 [[ARexxAPI/WRITELETTER|WRITELETTER]]  - Load a file into the internal text editor\\
 [[ARexxAPI/WRITEMAILTO|WRITEMAILTO]] - Fill the TO: header of a new message\\
 [[ARexxAPI/WRITEOPTIONS|WRITEOPTIONS]]  - Set the options of a new message\\
 [[ARexxAPI/WRITEQUEUE|WRITEQUEUE]]  - Move a new message to the *Outgoing* queue\\
 [[ARexxAPI/WRITEREPLYTO|WRITEREPLYTO]]  - Fill the REPLY-TO: header of a new message\\
 [[ARexxAPI/WRITESEND|WRITESEND]]  - Send a new message\\
 [[ARexxAPI/WRITESUBJECT|WRITESUBJECT]]  - Fill the SUBJECT: header of a new message\\
 [[ARexxAPI/WRITETO|WRITETO]]  - Fill the TO: header of a new message\\