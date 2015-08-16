Die User Klasse repräsentiert einen Proxer-Benutzter. Mithilfe dieser Klasse kann man alle Informationen von dessen Profil abrufen. Sie kann aber auch das System im Falle eines Chats repräsentieren.

> 1. [[Konstruktoren|User#konstruktoren]]
> 2. [[Felder|User#felder]]
> 3. [[Eigenschaften|User#eigenschaften]]
> 4. [[Methoden|User#methoden]]

***

##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 User(`string`, `int`, [[Senpai|Senpai]]) | Initialisiert die User-Klasse mit allen Standardeinstellungen.
 User(`string`, `int`, `System.Uri`, [[Senpai|Senpai]]) | Initialisiert die User-Klasse mit allen Standardeinstellungen, jedoch wird hier der Avatar schon durch die `Uri` festgelegt.

##Felder
   Name    | Typ | Beschreibung
---------- | ----------- | ------------
 System | [[User|User]] | Representiert das System.

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Avatar | `Uri` | Gibt den Link zu dem Avatar des Benutzers zurück. (Aktualisiert alle 5 Minuten bei Aufruf)
 Freunde | List\<[[User|User]]\> | Gibt die Freunde des Benutzers in einer Liste zurück. (Aktualisiert alle 5 Minuten bei Aufruf)
 ID | `int` | Gibt die ID des Benutzers zurück.
 Info | `string` | Gibt die Info des Benutzers als Html-Dokument zurück.  (Aktualisiert alle 5 Minuten bei Aufruf)
 Online | `bool` | Gibt zurück, ob der Benutzter zur Zeit online ist. (Aktualisiert alle 5 Minuten bei Aufruf)
 Punkte | `int` | Gibt zurück, wie viele Punkte der Benutzter momentan hat. (Aktualisiert alle 5 Minuten bei Aufruf)
 Rang | `string` | Gibt den Rang-namen des Benutzers zurück. (Aktualisiert alle 5 Minuten bei Aufruf) 
 Status | `string` | Gibt den Status des Benutzers zurück. (Aktualisiert alle 5 Minuten bei Aufruf)
 UserName | `string` | Gibt den Benutzernamen des Benutzers zurück.

##Methoden
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 getUNameFromID(`int`) | `string` | Gibt den Benutzernamen eines Benutzers mit der spezifizierten ID zurück
 isUserFriendOf([[User|User]], [[User|User]]) | `bool` | **[statisch]** Gibt zurück, ob die beiden [[User|User]] Freunde sind.