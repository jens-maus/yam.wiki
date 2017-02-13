
# Windows
The following pages are explaining the use of YAM based on the different windows it presents to the user during its use.

 * [[Windows/Mainwindow| Main window ]] How to receive and send mail, copy it, etc.
   * [[Windows/Mainwindow#FixFolderList| Folder list]]
   * [[Windows/Mainwindow#FixMessageList| Message list ]]
   * [[Windows/Mainwindow#FixToolbar| Toolbar ]]
 * [[Windows/Writewindow| Write window ]] Writing e-mail messages.
   * [[Windows/Writewindow#FixMessageSheet| Message sheet ]]
   * [[Windows/Writewindow#FixAttachmentSheet| Attachment sheet ]]
   * [[Windows/Writewindow#FixOptionsSheet| Options sheet ]]
   * [[Windows/Writewindow#FixGlossary| Glossary ]]
 * [[Windows/Readwindow| Read window ]] Reading e-mail messages.
   * [[Windows/Readwindow#FixToolbar| Toolbar ]]
 * [[Windows/Foldersettings| Folder settings ]] Editing a folder.
 * [[Windows/Addressbook| Addressbook ]] Saving useful addresses.
   * [[Windows/Addressbook#FixEdit| Entering addresses ]]
 * [[Windows/Mailtransfers| Mail transfers ]] Downloading and sending messages.
 * [[Windows/Searchwindow| Search window ]] Finding a particular message.
   * [[Configuration#FixComparison| Search criteria ]]
 * [[Windows/Userswindow| Multiple Users ]] Defining multiple users.

[](#FixDrag)
## Drag & Drop
Like many modern programmes, YAM supports drag&drop.  This means that
you can grab an object with the left mouse button and drop it over
another object by releasing the mouse button to trigger some operation.

YAM supports the following drag&drop operations:


  ||Source           ||Destination      ||Operation    ||
  ||||||-----------------------------------------------------------------------||
  ||Message list     ||Recipient field  ||Extract recipient from message||
  ||Message list     ||Attachment list  ||Add message as attachment||
  ||Message list     ||Folder list      ||Move messages||
  ||Folder list      ||Folder list      ||Rearrange folders||
  ||Attachment list  ||Attachment list  ||Rearrange attachments||
  ||Address book     ||Address book     ||Rearrange address book entries||
  ||Address book     ||Recipient field  ||Get recipient from address book||
  ||Address book     ||Editor window    ||Insert address in letter||
  ||Address book     ||Member list      ||Add members to distribution list||
  ||Member list      ||Member list      ||Rearrange list members||
  ||Text file        ||Editor window    ||Insert file in letter||
  ||Text file        ||Attachment list  ||Add file as attachment||
  ||Text file        ||AppIcon          ||Use file as text in new message||
  ||Binary file      ||AppIcon          ||Use file as attachment in new message||
  ||Binary file      ||Editor window    ||Add file as attachment||
  ||Binary file      ||Attachment list  ||Add file as attachment||
