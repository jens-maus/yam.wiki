# Référence - Interface ARexx
À l'aide de scripts ARexx vous pouvez ajouter de nouvelles fonctions
à YAM ou bien lui laissé effectuer des fonctions automatiquement. YAM offre
un ensemble de commandes (listées [[#FixListByName|par nom]] et [[#FixListByFunction|par fonction]]), qui peuvent être appelées à travers
le port ARexx « YAM ». Il y aura des explications tout au long des
sous-chapitres en utilisant le format suivant :



 NOM::
     Le nom de la commande, une courte description de ce qu'elle fait et
     la version de YAM depuis laquelle elle est implémentée.

 SYNTAXE::
     Les arguments et options acceptés par la commande. La syntaxe utilise
     des caractères spéciaux pour indiquer le type particulier de l'argument
     attendu, en suivant le style de l'AmigaOS :

     `/A`   Le paramètre est facultatif\\
     `/K`   Le paramètre doit être précédé du mot clé\\
     `/N`   Argument ou résultat numérique\\
     `/M`   L'argument ou le résultat est une liste composée (de zéro à plus) éléments\\
     `/S`   Le paramètre fonctionne comme un interrupteur ; il est activé quand il est mentionné.\\

 FONCTION::
     Donne une description de la commande.

 ENTREE::
     Décrit en détail les paramètres acceptés par la commande.
     Prenez garde lorsque vous passez des arguments contenant des
     espaces. Par exemple :

          {{{#!arexx
          sub = 'Hello World'
          'WRITESUBJECT' sub
          }}}

     ne fonctionnera pas. Il aurait fallu écrire :

          {{{#!arexx
          'WRITESUBJECT "'sub'"'
          }}}

     ou

          {{{#!arexx
          'WRITESUBJECT "Hello World"'
          }}}


     Veuillez noter qu'à cause de l'utilisation en interne de la fonction
     ReadArgs(), l'hôte ARexx nécessite l'échappement de certains caractères
     spéciaux comme un retour à la ligne (0x0a) ou le caractère d'échappement
     (0x1b) si vous voulez qu'il soit inclus dans votre chaine finale, dans le
     cas contraire, il sera éliminé par la fonction ReadArgs().

     Cela signifie que vous devez utiliser les séquences d'échappement
     suivantes dans vos chaines de caractères :

     `*N` remplace 0x0a\\
     `*E` remplace 0x1b\\
     `**` remplace *\\
     `*"` remplace "\\

     Par exemple la commande suivante écrit un chaine de caractère contenant
     un retour à la ligne dans l'éditeur :

     {{{#!arexx
     'WRITEEDITOR "TEXT Bonjour Joe,*N je voudrais vous rencontrer."'
     }}}

     Si un paramètre représente un nom de fichier, vous devez garder à l'esprit que les noms de fichier sous AmigaOS peuvent contenir des espacements ou autres caractères spéciaux qui ferant qu'ARexx traitera le nom comme plusieurs mots au lieu d'un seul mot. De ce fait, un nom de fichier devrait *toujours* être entouré de guillemets ("), qu'importe qu'il contient des espaces ou pas.  Les scripts peuvent facilement être testés pour ce cas en procurant un fichier du disque RAM; par exemple "RAM Disk:/foo/bar".

 RESULTAT::
     Retourne un résultat attendu.
     Les commandes peuvent retourner un résultat de trois manières différentes.
     Jetez un oeil aux _exemples_ qui utilisent la commande FOLDERINFO :

          {{{#!arexx
          FOLDERINFO
            -> RESULT = "0 Reçus incoming 10 2 4 23030 1"
          }}}

          {{{#!arexx
          FOLDERINFO VAR fi
            -> fi = "0 Reçus incoming 10 2 4 23030 1"
          }}}

          {{{#!arexx
          FOLDERINFO STEM fi.
            -> fi.number = 0
               fi.name = "Reçus"
               fi.path = "incoming"
               fi.total = 10               
               fi.new = 2
               fi.unread = 4
               fi.size = 23030
               fi.type = 1
             }}}

     Un autre exemple qui retourne un résultat de type `/M` :

          {{{#!arexx
          ADDRFIND STEM found. "Marcel Beck" NAMEONLY
            -> found.alias.count = 2
               found.alias.0 = "Mars"
               found.alias.1 = "mbe"
          }}}

 ATTENTION::
     Toutes sortes d'informations auxquelles il faut prêter attention en utilisant cette commande.

 NOTES::
     Remarques variées sur la commande.

 EXEMPLE::
     Un bout de code ARexx pour illustrer l'utilisation de la commande.

 BUGS::
     Problèmes connus ou corrigés avec cette commande.

 VOIR AUSSI::
     Liens relatifs à d'autres commandes.

[](#FixListByFunction)
## Liste des commandes ARexx groupées par fonction

### Commandes founies par MUI
 [[ARexxAPI/HELP|HELP]]  - Affiche une liste de toutes les commandes ARexx supportées.\\
 [[ARexxAPI/HIDE|HIDE]]  - Icônifie YAM.\\
 [[ARexxAPI/INFO|INFO]]  - Affiche les informations sur le programme.\\
 [[ARexxAPI/QUIT|QUIT]]  - Quitte YAM.\\
 [[ARexxAPI/SCREENTOBACK|SCREENTOBACK]]  - Place l'écran de YAM en arrière plan.\\
 [[ARexxAPI/SCREENTOFRONT|SCREENTOFRONT]]  - Place l'écran de YAM au premier plan.\\
 [[ARexxAPI/SHOW|SHOW]]  - Désicônifie YAM.\\

### Gestion du carnet d'adresses
 [[ARexxAPI/ADDRDELETE|ADDRDELETE]]  - Supprime une entrée du carnet d'adresses.\\
 [[ARexxAPI/ADDREDIT|ADDREDIT]]  - Rempli les champs de l'entrée actuelle du carnet d'adresses.\\
 [[ARexxAPI/ADDRFIND|ADDRFIND]]  - Recherche une entrée dans le carnet d'adresses.\\
 [[ARexxAPI/ADDRGOTO|ADDRGOTO]]  - Sélectionne une entrée du carnet d'adresses avec alias.\\
 [[ARexxAPI/ADDRINFO|ADDRINFO]]  - Retourne les informations d'une entrée référencée par un alias.\\
 [[ARexxAPI/ADDRLOAD|ADDRLOAD]]  - Charge un carnet d'adresses avec son nom de fichier.\\
 [[ARexxAPI/ADDRNEW|ADDRNEW]]  - Crée une nouvelle entrée dans le carnet d'adresses.\\
 [[ARexxAPI/ADDRRESOLVE|ADDRRESOLVE]]  - Retrouve un alias ou un nom.\\
 [[ARexxAPI/ADDRSAVE|ADDRSAVE]]  - Sauve le carnet d'adresses sous un nom donné.\\

### Opérations générales sur les dossiers
 [[ARexxAPI/FLUSHINDEXES|FLUSHINDEXES]]  - Libérer les indexs de tous les dossiers.\\
 [[ARexxAPI/FOLDERINFO|FOLDERINFO]]  - Retourne les informations sur le dossier donné.\\
 [[ARexxAPI/GETFOLDERINFO|GETFOLDERINFO]]  - Retourne les informations sur le dossier en cours.\\
 [[ARexxAPI/MAILFILTER|MAILFILTER]]  - Filtre les messages du dossier en cours.\\
 [[ARexxAPI/MAILUPDATE|MAILUPDATE]]  - Met à jour l'index du dossier en cours.\\
 [[ARexxAPI/NEWMAILFILE|NEWMAILFILE]]  - Retourne la zone de message libre pour un dossier donné.\\

### Gestion de l'interface
 [[ARexxAPI/APPBUSY|APPBUSY]]  - Place YAM en mode occupé.\\
 [[ARexxAPI/APPNOBUSY|APPNOBUSY]]  - Place YAM en mode disponible (non-occupé).\\
 [[ARexxAPI/LISTFREEZE|LISTFREEZE]]  - Désactive les mises à jour graphique d'une liste.\\
 [[ARexxAPI/LISTUNFREEZE|LISTUNFREEZE]]  - Réactive les mises à jour graphique d'une liste.\\
 [[ARexxAPI/READCLOSE|READCLOSE]]  - Ferme la fenêtre de lecture active.\\
 [[ARexxAPI/RESTART|RESTART]]  - Redémarre YAM\\

### Sélection des messages et dossiers
 [[ARexxAPI/GETSELECTED|GETSELECTED]]  - Donne la position des messages sélectionnées dans le dossier en cours.\\
 [[ARexxAPI/LISTSELECT|LISTSELECT]]  - Sélectionne les messages du dossier en cours.\\
 [[ARexxAPI/SETFOLDER|SETFOLDER]]  - sélectionne le dossier en cours.\\
 [[ARexxAPI/SETMAIL|SETMAIL]]  - sélectionne le message en cours dans le dossier en cours par son numéro.\\
 [[ARexxAPI/SETMAILFILE| SETMAILFILE       ]]  - sélectionne le message en cours dans le dossier en cours par son nom de fichier.\\

### Manipulation des messages
 [[ARexxAPI/GETMAILINFO|GETMAILINFO]]  - Affiche les informations sur le message en cours.\\
 [[ARexxAPI/MAILARCHIVE|MAILARCHIVE]]  - Déplace les messages sélectionnés vers un autre dossier.\\
 [[ARexxAPI/MAILBOUNCE|MAILBOUNCE]]  - Détourne le message actuellement sélectionné.\\
 [[ARexxAPI/MAILCHANGESUBJECT|MAILCHANGESUBJECT]]  - Change le  sujet du/des message(s) sélectionné(s).\\
 [[ARexxAPI/MAILCOPY|MAILCOPY]]  - Duplique le(s) message(s) sélectionné(s).\\
 [[ARexxAPI/MAILDELETE|MAILDELETE]]  - Efface le(s) message(s) sélectionné(s).\\
 [[ARexxAPI/MAILEDIT|MAILEDIT]]  - Édite le message sélectionné.\\
 [[ARexxAPI/MAILEXPORT|MAILEXPORT]]  - Exporte le(s) message(s) sélectionné(s) dans un fichier.\\
 [[ARexxAPI/MAILIMPORT|MAILIMPORT]]  - Importe les messages d'un fichier dans le dossier en cours.\\
 [[ARexxAPI/MAILINFO|MAILINFO]]  - Affiche les informations sur un message donné.\\
 [[ARexxAPI/MAILMOVE|MAILMOVE]]  - Déplace le(s) message(s) sélectionné(s) vers un autre dossier.\\
 [[ARexxAPI/MAILREAD|MAILREAD]]  - Lit le message sélectionné.\\
 [[ARexxAPI/MAILREPLY|MAILREPLY]]  - Répond au message sélectionné.\\
 [[ARexxAPI/MAILSTATUS|MAILSTATUS]]  - Change le statut de(s) message(s) sélectionné(s).\\
 [[ARexxAPI/READINFO|READINFO]]  - Obtient des informations sur les documents joints dans le message lu.\\
 [[ARexxAPI/READPRINT|READPRINT]]  - Imprime un document joint.\\
 [[ARexxAPI/READSAVE|READSAVE]]  - Sauvegarde un document joint.\\
 [[ARexxAPI/SETFLAG|SETFLAG]]  - Active l'état PERmanent ou VOLatile d'un message.\\

### Gestion du réseau
 [[ARexxAPI/GETURL|GETURL]]  - Télécharge un fichier à partir d'une URL de Web donnée.\\
 [[ARexxAPI/ISONLINE|ISONLINE]]  - Détecte quand YAM transfère des messages.\\
 [[ARexxAPI/MAILCHECK|MAILCHECK]]  - Rapatrie les nouveaux messages.\\
 [[ARexxAPI/MAILSEND|MAILSEND]]  - Envoie les messages du dossier *en attente*.\\
 [[ARexxAPI/MAILSENDALL|MAILSENDALL]]  - Envoie tous les messages du dossier *en attente*.\\

### Informations utilisateur
 [[ARexxAPI/GETCONFIGINFO|GETCONFIGINFO]]  - Affiche les informations sur l'utilisateur en cours.\\
 [[ARexxAPI/REQUEST|REQUEST]]  - Demande à l'utilisateur de faire un choix.\\
 [[ARexxAPI/REQUESTFILE|REQUESTFILE]]  - Demande à l'utilisateur de sélectionner un fichier.\\
 [[ARexxAPI/REQUESTFOLDER|REQUESTFOLDER]]  - Demande à l'utilisateur de choisir un dossier.\\
 [[ARexxAPI/REQUESTSTRING|REQUESTSTRING]]  - Demande à l'utilisateur une chaîne de caractères.\\
 [[ARexxAPI/USERINFO|USERINFO]]  - Affiche les informations concernant l'utilisateur actuel.\\

### Écrire un nouveau message
 [[ARexxAPI/MAILFORWARD|MAILFORWARD]]  - Retransmet le message actuellement sélectionné.\\
 [[ARexxAPI/MAILWRITE|MAILWRITE]]  - Ouvre une nouvelle fenêtre d'édition pour composer un message.\\
 [[ARexxAPI/WRITEATTACH|WRITEATTACH]]  - Joint un fichier au nouveau message.\\
 [[ARexxAPI/WRITEBCC|WRITEBCC]]  - Remplit l'en-tête BCC: d'un nouveau message.\\
 [[ARexxAPI/WRITECC|WRITECC]]  - Remplit l'en-tête CC: d'un nouveau message.\\
 [[ARexxAPI/WRITEEDITOR|WRITEEDITOR]]  - Passe une commande ARexx à l'éditeur interne.\\
 [[ARexxAPI/WRITEFROM|WRITEFROM]]  - Remplit l'en-tête FROM: d'un nouveau message.\\
 [[ARexxAPI/WRITELETTER|WRITELETTER]]  - Charge un fichier texte dans l'éditeur interne.\\
 [[ARexxAPI/WRITEMAILTO|WRITEMAILTO]]  - Remplit l'en-tête TO: d'un nouveau message.\\
 [[ARexxAPI/WRITEOPTIONS|WRITEOPTIONS]]  - Active des options d'un nouveau message.\\
 [[ARexxAPI/WRITEQUEUE|WRITEQUEUE]]  - Déplace un nouveau message dans le dossier *Outgoing* (attente).\\
 [[ARexxAPI/WRITEREPLYTO|WRITEREPLYTO]]  - Remplit l'en-tête REPLY-TO: d'un nouveau message.\\
 [[ARexxAPI/WRITESEND|WRITESEND]]  - Envoi un nouveau message.\\
 [[ARexxAPI/WRITESUBJECT|WRITESUBJECT]]  - Remplit l'en-tête SUBJECT: d'un nouveau message.\\
 [[ARexxAPI/WRITETO|WRITETO]]  - Remplit l'en-tête TO: d'un nouveau message.\\

[](#FixListByName)
## Liste alphabétique des commandes ARexx
 [[ARexxAPI/ADDRDELETE|ADDRDELETE]]  - Supprime une entrée du carnet d'adresses.\\
 [[ARexxAPI/ADDREDIT|ADDREDIT]]  - Rempli les champs de l'entrée actuelle du carnet d'adresses.\\
 [[ARexxAPI/ADDRFIND|ADDRFIND]]  - Recherche une entrée dans le carnet d'adresses.\\
 [[ARexxAPI/ADDRGOTO|ADDRGOTO]]  - Sélectionne une entrée du carnet d'adresses avec alias.\\
 [[ARexxAPI/ADDRINFO|ADDRINFO]]  - Retourne les informations d'une entrée référencée par un alias.\\
 [[ARexxAPI/ADDRLOAD|ADDRLOAD]]  - Charge un carnet d'adresses avec son nom de fichier.\\
 [[ARexxAPI/ADDRNEW|ADDRNEW]]  - Crée une nouvelle entrée dans le carnet d'adresses.\\
 [[ARexxAPI/ADDRRESOLVE|ADDRRESOLVE]]  - Retrouve un alias ou un nom.\\
 [[ARexxAPI/ADDRSAVE|ADDRSAVE]]  - Sauve le carnet d'adresses sous un nom donné.\\
 [[ARexxAPI/APPBUSY|APPBUSY]]  - Place YAM en mode occupé.\\
 [[ARexxAPI/APPNOBUSY|APPNOBUSY]]  - Place YAM en mode disponible (non-occupé).\\
 [[ARexxAPI/FLUSHINDEXES|FLUSHINDEXES]]  - Libérer les indexs de tous les dossiers.\\
 [[ARexxAPI/FOLDERINFO|FOLDERINFO]]  - Retourne les informations sur le dossier donné.\\
 [[ARexxAPI/GETCONFIGINFO|GETCONFIGINFO]]  - Affiche les informations sur l'utilisateur en cours.\\
 [[ARexxAPI/GETFOLDERINFO|GETFOLDERINFO]]  - Retourne les informations sur le dossier en cours.\\
 [[ARexxAPI/GETMAILINFO|GETMAILINFO]]  - Affiche les informations sur le message en cours.\\
 [[ARexxAPI/GETSELECTED|GETSELECTED]]  - Donne la position des messages sélectionnées dans le dossier en cours.\\
 [[ARexxAPI/GETURL|GETURL]]  - Télécharge un fichier à partir d'une URL de Web donnée.\\
 [[ARexxAPI/HELP|HELP]]  - Affiche une liste de toutes les commandes ARexx supportées.\\
 [[ARexxAPI/HIDE|HIDE]]  - Icônifie YAM.\\
 [[ARexxAPI/INFO|INFO]]  - Affiche les informations sur le programme.\\
 [[ARexxAPI/ISONLINE|ISONLINE]]  - Détecte quand YAM transfère des messages.\\
 [[ARexxAPI/LISTFREEZE|LISTFREEZE]]  - Désactive les mises à jour graphique d'une liste.\\
 [[ARexxAPI/LISTSELECT|LISTSELECT]]  - Sélectionne les messages du dossier en cours.\\
 [[ARexxAPI/LISTUNFREEZE|LISTUNFREEZE]]  - Réactive les mises à jour graphique d'une liste.\\
 [[ARexxAPI/MAILARCHIVE|MAILARCHIVE]]  - Déplace les messages sélectionnés vers un autre dossier.\\
 [[ARexxAPI/MAILBOUNCE|MAILBOUNCE]]  - Détourne le message actuellement sélectionné.\\
 [[ARexxAPI/MAILCHANGESUBJECT|MAILCHANGESUBJECT]]  - Change le sujet du/des message(s) sélectionné(s).\\
 [[ARexxAPI/MAILCHECK|MAILCHECK]]  - Rapatrie les nouveaux messages.\\
 [[ARexxAPI/MAILCOPY|MAILCOPY]]  - Duplique le(s) message(s) sélectionné(s).\\
 [[ARexxAPI/MAILDELETE|MAILDELETE]]  - Efface le(s) message(s) sélectionné(s).\\
 [[ARexxAPI/MAILEDIT|MAILEDIT]]  - Édite le message sélectionné.\\
 [[ARexxAPI/MAILEXPORT|MAILEXPORT]]  - Exporte le(s) message(s) sélectionné(s) dans un fichier.\\
 [[ARexxAPI/MAILFILTER|MAILFILTER]]  - Filtre les messages du dossier en cours.\\
 [[ARexxAPI/MAILFORWARD|MAILFORWARD]]  - Retransmet le message actuellement sélectionné.\\
 [[ARexxAPI/MAILIMPORT|MAILIMPORT]]  - Importe les messages d'un fichier dans le dossier en cours.\\
 [[ARexxAPI/MAILINFO|MAILINFO]]  - Affiche les informations sur un message donné.\\
 [[ARexxAPI/MAILMOVE|MAILMOVE]]  - Déplace le(s) message(s) sélectionné(s) vers un autre dossier.\\
 [[ARexxAPI/MAILREAD|MAILREAD]]  - Lit le message sélectionné.\\
 [[ARexxAPI/MAILREPLY|MAILREPLY]]  - Répond au message sélectionné.\\
 [[ARexxAPI/MAILSEND|MAILSEND]]  - Envoie les messages du dossier *en attente*.\\
 [[ARexxAPI/MAILSENDALL|MAILSENDALL]]  - Envoie tous les messages du dossier *en attente*.\\
 [[ARexxAPI/MAILSTATUS|MAILSTATUS]]  - Change le statut de(s) message(s) sélectionné(s).\\
 [[ARexxAPI/MAILUPDATE|MAILUPDATE]]  - Met à jour l'index du dossier en cours.\\
 [[ARexxAPI/MAILWRITE|MAILWRITE]]  - Ouvre une nouvelle fenêtre d'édition pour composer un message.\\
 [[ARexxAPI/NEWMAILFILE|NEWMAILFILE]]  - Retourne une zone de message libre pour le dossier donné.\\
 [[ARexxAPI/QUIT|QUIT]]  - Quitte YAM.\\
 [[ARexxAPI/READCLOSE|READCLOSE]]  - Ferme la fenêtre de lecture active.\\
 [[ARexxAPI/READINFO|READINFO]]  - Affiche les informations sur les documents joints dans le message lu.\\
 [[ARexxAPI/READPRINT|READPRINT]]  - Imprime un document joint.\\
 [[ARexxAPI/READSAVE|READSAVE]]  - Sauvegarde un document joint.\\
 [[ARexxAPI/REQUEST|REQUEST]]  - Demande à l'utilisateur de faire un choix.\\
 [[ARexxAPI/REQUESTFILE|REQUESTFILE]]  - Demande à l'utilisateur de sélectionner un fichier.\\
 [[ARexxAPI/REQUESTFOLDER|REQUESTFOLDER]]  - Demande à l'utilisateur de choisir un dossier.\\
 [[ARexxAPI/REQUESTSTRING|REQUESTSTRING]]  - Demande à l'utilisateur une chaîne de caractères.\\
 [[ARexxAPI/RESTART|RESTART]]  - Redémarre YAM\\
 [[ARexxAPI/SCREENTOBACK|SCREENTOBACK]]  - Place l'écran de YAM en arrière plan.\\
 [[ARexxAPI/SCREENTOFRONT|SCREENTOFRONT]]  - Place l'écran de YAM au premier plan.\\
 [[ARexxAPI/SETFLAG|SETFLAG]]  - Active l'état PERmanent ou VOLatile d'un message.\\
 [[ARexxAPI/SETFOLDER|SETFOLDER]]  - sélectionne le dossier en cours.\\
 [[ARexxAPI/SETMAIL|SETMAIL]]  - sélectionne le message en cours dans le dossier en cours par son numéro.\\
 [[ARexxAPI/SETMAILFILE|SETMAILFILE]]  - sélectionne le message en cours dans le dossier en cours par son nom de fichier.\\
 [[ARexxAPI/SHOW|SHOW]]  - Désicônifie YAM.\\
 [[ARexxAPI/USERINFO|USERINFO]]  - Affiche les informations concernant l'utilisateur actuel.\\
 [[ARexxAPI/WRITEATTACH|WRITEATTACH]]  - Joint un fichier au nouveau message.\\
 [[ARexxAPI/WRITEBCC|WRITEBCC]]  - Remplit l'en-tête BCC: d'un nouveau message.\\
 [[ARexxAPI/WRITECC|WRITECC]]  - Remplit l'en-tête CC: d'un nouveau message.\\
 [[ARexxAPI/WRITEEDITOR|WRITEEDITOR]]  - Passe une commande ARexx à l'éditeur interne.\\
 [[ARexxAPI/WRITEFROM|WRITEFROM]]  - Remplit l'en-tête FROM: d'un nouveau message.\\
 [[ARexxAPI/WRITELETTER|WRITELETTER]]  - Charge un fichier texte dans l'éditeur interne.\\
 [[ARexxAPI/WRITEMAILTO|WRITEMAILTO]]  - Remplit l'en-tête TO: d'un nouveau message.\\
 [[ARexxAPI/WRITEOPTIONS|WRITEOPTIONS]]  - Active des options d'un nouveau message.\\
 [[ARexxAPI/WRITEQUEUE|WRITEQUEUE]]  - Déplace un nouveau message dans le dossier *Outgoing* (attente).\\
 [[ARexxAPI/WRITEREPLYTO|WRITEREPLYTO]]  - Remplit l'en-tête REPLY-TO: d'un nouveau message.\\
 [[ARexxAPI/WRITESEND|WRITESEND]]  - Envoi un nouveau message.\\
 [[ARexxAPI/WRITESUBJECT|WRITESUBJECT]]  - Remplit l'en-tête SUBJECT: d'un nouveau message.\\
 [[ARexxAPI/WRITETO|WRITETO]]  - Remplit l'en-tête TO: d'un nouveau message.\\