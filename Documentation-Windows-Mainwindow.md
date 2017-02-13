
# Main window
YAM's main window is laid out as shown:


   Menu bar: [[Menus#FixMainProject| Project ]]  Edit  Navigation  [[Menus#FixMainFolder| Folder ]] [[Menus#FixMainMessage| Message ]] [[Menus#FixMainSettings| Settings ]] [[Menus#FixMainScripts| Scripts ]]  Help

```
  .--------------------------------------------------------.
  |                Toolbar                                 |
  |--------------------------------------------------------|
  |                       Status bar                       |
  |--------------------------------------------------------|
  |                 |                                      |
  |                 |            Message list              |
  |  Folder list    |                                      |
  |                 |      This shows the contents         |
  |                 |      of the selected folder          |
  |                 |--------------------------------------|
  |                 |                                      |
  |                 |       Embedded read pane             |
  |                 |       Shows the contents of the      |
  |                 |       currently selected mail        |
  |                 |                                      |
  `-----------------^--------------------------------------'
```

[](#FixFolderList)
### Folder list
The following six standard 'mailbox' folders are always present:

*Incoming*
     This mailbox holds new messages addressed to you.  Whenever
     you download new mail, this is where the new messages will go
     initially.  You can, however, redistribute incoming messages
     to other folders, as desired, using [[Configuration#FixFilters| filters ]].

*Outgoing*
     This mailbox holds the messages which you have written and which
     you intend to transmit the next time you go online.

*Sent*
     Here you can see the messages which you have already sent.
     Messages are moved to this box (from 'Outgoing') when they are
     actually transmitted.  Again, you can use [[Configuration#FixFilters| filters ]] to transfer
     sent messages to other folders.

*Trash*
     This box contains messages marked for deletion.  Normally messages
     are not actually deleted from the hard disk until you quit YAM.
     This allows you to recover messages deleted earlier in the session.

*Drafts*

*Spam*

-----

Using the [[Menus#FixMainFolder| folder menu ]] you can create more folders to hold messages
which you have received and/or sent, so you can arrange the mails in
whatever way you like, including arranging them in groups.

The folder list can have upto five columns: Name of the folder,
number of messages (in total, new or unread) as well as the size of
the folder.  Which of these columns are actually shown depends on how
you set up [[Configuration#FixLookFolderList| lists ]] in the configuration; you can also use the context
menu (click RMB on the column headings) to have some columns temporary
enabled or disabled.  The column widths can be adjusted by using the
mouse to drag the thin lines separating the column headings in the
folder list itself.  The order of the columns can be modified by
dragging the column headings sideways.

The folders themselves can be rearranged by [[Windows#FixDrag| Drag&Drop ]].

If the name of the folder is shown in white, this means that the box
contains new or unread mail.  When the numerical indication is missing,
this shows that the folder has not been scanned, which saves storage
space.

The coloring of folder groups is special: they always appear in white,
as in "Personal".  If a folder in a group contains new or unread mail,
the name of the group will show up as bold, as in "*Personal*".

If you "park" the mouse pointer over the list for some seconds, a
help bubble containing information about the current folder pops up.

To see the contents of any particular folder, click on that row in the
folder list.  The message list appears at the right, maybe after a slight
pause.

You can also use the numeric keys 0..9 to change the current folder
to one of the first 10 folders in the list ('0' for the first folder,
'1' for the second, etc.).  If the key you press applies to the current
folder, the message list will be refreshed instead.

Double-clicking an entry in the list opens the [[Foldersettings| configuration window ]]
where you can edit the properties of the selected folder or group.

[](#FixMessageList)
### Message list
The message list can have upto eight columns, the contents being
set in the [[Configuration#FixLookMessageList| lists ]] configuration.  You can also use the context menu
(click RMB on the column headings) to have some columns temporary enabled
or disabled.

*Message status*
     One or more icons showing the status of the message.
[](#FixStatus)
 ||   Message status            ||    Icon     ||
 ||||------------------------------------------------------------------------||
 ||New messages                  ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_new)]]||
 ||||  New, unread message downloaded the last time mail was collected.||
 ||||||
 ||Unread messages               ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_unread)]]||
 ||||  Messages which have not yet been read.||
 ||||||
 ||Read messages                 ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_old)]]||
 ||||  Messages which have already been read.||
 ||||||
 ||Answered messages             ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_reply)]]||
 ||||  Messages which have already been answered.||
 ||||||
 ||Forwarded messages            ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_forward)]]||
 ||||  Messages which have been forwarded to a third party.||
 ||||||
 ||Unsent messages               ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_waitsend)]]||
 ||||  Messages in 'Outgoing', ready to send.||
 ||||||
 ||Held messages                 ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_hold)]]||
 ||||  Messages in 'Outgoing' which need further work before sending.||
 ||||||
 ||Sent messages                 ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_sent)]]||
 ||||  Messages which have already been sent.||
 ||||||
 ||Failed messages               ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_error)]]||
 ||||  Messages which failed, due to an error encountered in transmission.||
 ||||||
 ||Messages with attachment(s)   ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_attach)]]||
 ||||  Messages with one or more files attached.||
 ||||||
 ||Locked messages               ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_crypt)]]||
 ||||  Messages which have been encrypted with PGP.||
 ||||||
 ||Signed messages               ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_signed)]]||
 ||||  Messages which have been signed with PGP.||
 ||||||
 ||Status report                 ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_report)]]||
 ||||  Automatic reply from the mail server or the recipient's mail program.||
 ||||||
 ||Important message             ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_urgent)]]||
 ||||  Message noted as important by the sender.||
 ||||||
 ||Marked messages               ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_mark)]]||
 ||||  Messages which have been locally "marked" for some reason.||
 ||||||
 ||Spam                               ||[[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_spam)]]||
 ||||  Messages marked as spam.||

*Sender/Recipient*
     E-mail address or, in this case, the name of the sender or
     recipient of the message, depending on the type of mailbox.  If
     the message was sent to several people at the same time, a little
     icon appears in front of the name, showing three tiny heads.
     [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/status/status_group)]]

*Subject*
     Subject of the message.  When the messages are sorted according
     to the subject, the prefixes Re: and AW: are ignored.

*Date*
     The date the message was written, calculated according to the
     local time (for you).  For this to work, both you and the sender
     must have set your correct [[Configuration#FixTimezone| timezone ]], and the system date and
     time must be correct on both ends.

*Filename*
     Name of the file containing the message.

*Reply address*
     Contents of the "Reply-To:" header in the message.  If this is
     missing, then the sender's address is given (the "From:" header).

*Size*
     Size of the message.

*Date sent/received*
     The date the message was sent or received, depending on the type
     of mailbox.  Again, for this to work properly, both you and the
     sender must have set your correct [[Configuration#FixTimezone| timezone ]], and the system
     date and time must be correct on both ends.

-----

The column widths can be adjusted by using the mouse to drag the
thin lines separating the column headings in the message list itself.
The order of the columns can be modified by dragging the column headings
sideways.

A little arrow in the one of the column headings shows how the
messages are sorted.  One click on a column heading causes the messages
to be sorted according to this property.  A second click on the same
heading reverses the order of sorting (Z->A instead of A->Z).  To set
the second sort key, keep the Shift key pressed while clicking on the
column heading.  These changes are only temporary; if you want to make
them permanent you must do this in the [[Foldersettings#FixSort| folder settings ]] window.

If you "park" the mouse pointer over the list for some seconds, a
help bubble containing information about the current message pops up.

A double click on an entry in the list opens a [[Readwindow| Read window ]] and
displays the corresponding message.  You can use the mouse to move
messages to another folder.  Click on an entry and drag down (holding
the left mouse button) to mark a block of messages.  Then click and
[[Windows#FixDrag| drag ]] the marked block to the left, into the folder list, and drop it
onto the chosen folder.

[](#FixToolbar)
### Toolbar
The toolbar gives you easy access the most frequently used functions.

   || 1 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Read)]]|| 2 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Edit)]]|| 3 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Move)]]|| 4 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Delete)]]|| 5 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_GetAddr)]]||  || 6 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_NewMail)]]|| 7 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Reply)]]|| 8 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Forward)]]||  || 9 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_GetMail)]]||10 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_SendAll)]]||  ||11 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Spam)]]||12 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Filter)]]||13 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Find)]]||14 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_AddrBook)]]||15 [[Image(http://yam.ch/export/HEAD/trunk/resources/themes/default/toolbar/tb_Config)]]||

The table shows the equivalences between buttons (position and
label), keyboard shortcuts and menu commands.  You can choose whether
to show icons, labels or both on the buttons: see [[Menus#FixSettingsMui| Settings/MUI ]].


 ||     Button   ||   Shortcut  ||  Equivalent to menu...  ||
 ||||||-----------------------------------------------------------------------||
 || 1   [[Read]]      ||D,<return>  ||[[Menus#FixMainMessageRead| Message/Read ]]||
 || 2   [[Edit]]      ||E           ||[[Menus#FixMainMessageEdit| Message/Edit ]]||
 || 3   [[Move]]      ||V           ||[[Menus#FixMainMessageMove| Message/Move... ]]||
 || 4   [[Delete]]    ||L,<del>     ||[[Menus#FixMainMessageDelete| Message/Delete ]]||
 || 5   [[GetAdd]]    ||T           ||[[Menus#FixMainMessageAddress| Message/Save Address... ]]||
 || || || ||
 || 6   [[New]]       ||N           ||[[Menus#FixMainMessageNew| Message/Write ]]||
 || 7   [[Reply]]     ||R           ||[[Menus#FixMainMessageReply| Message/Reply... ]]||
 || 8   [[Forward]]   ||W           ||[[Menus#FixMainMessageForward| Message/Forward... ]]||
 || || || ||
 || 9   [[Get]]       ||G           ||[[Menus#FixMainFolderGet| Folder/Get new mail ]]||
 || 10   [[Send]]      ||S           ||[[Menus#FixMainFolderSend| Folder/Send queued mail ]]||
 || || || ||
 || 11   [[Spam]]      ||A           ||[[Menus#FixMainFolderSpam| Folder/Apply Spam filter ]]||
 || 12   [[Filter]]    ||I           ||[[Menus#FixMainFolderFilter| Folder/Filter ]]||
 || 13   [[Find]]      ||F           ||[[Menus#FixMainFolderSearch| Folder/Search... ]]||
 || 14   [[Addr]]      ||A           ||[[Menus#FixMainSettingsAddress| Settings/Address book... ]]||
 || 15   [[Config]]    ||C           ||[[Menus#FixMainSettingsConfig| Settings/Configuration... ]]||


Additional features are available by clicking a toolbar button while
holding down a certain qualifier key:

 Shift + [[Delete]]    Immediately deletes the messages\\
 Shift + [[Reply]]     Forces a private reply (address in the "From:" field is used)\\
 Shift + [[Forward]]   Bounces the message\\
 Shift + [[Get]]       Starts a mail exchange\\
 Shift + [[Filter]]    Filters the active message(s) only\\
 Alt   + [[Reply]]     Forces a mailing list reply (address in the "Reply-To:" field is used)\\
 Ctrl  + [[Reply]]     Omits quoting of the original message\\
 Ctrl  + [[Forward]]   Omits forwarding of the attachments\\
