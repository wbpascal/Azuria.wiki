Die User Klasse repräsentiert einen Proxer-Benutzer. Mithilfe dieser Klasse kann man alle Informationen von dessen Profil abrufen. Sie kann aber auch das System im Falle eines Chats repräsentieren.

> 1. [[Konstruktoren|User#konstruktoren]]
> 2. [[Felder|User#felder]]
> 3. [[Eigenschaften|User#eigenschaften]]
> 4. [[Methoden|User#methoden]]

***

##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 User(`int`, [[Senpai|Senpai]]) | Initialisiert die User-Klasse mit allen Standardeinstellungen.

##Felder
   Name    | Typ | Beschreibung
---------- | ----------- | ------------
 System | [[User|User]] | Representiert das System.

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Avatar | `Uri` | Gibt den Link zu dem Avatar des Benutzers zurück. (**ACHTUNG:** Hat keinen Wert, bis [[initUser()|User#methoden]] aufgerufen wird)
 Freunde | List\<[[User|User]]\> | Gibt die Freunde des Benutzers in einer Liste zurück. (**ACHTUNG:** Hat keinen Wert, bis [[initUser()|User#methoden]] aufgerufen wird)
 ID | `int` | Gibt die ID des Benutzers zurück.
 Info | `string` | Gibt die Info des Benutzers als Html-Dokument zurück. (**ACHTUNG:** Hat keinen Wert, bis [[initUser()|User#methoden]] aufgerufen wird)
 Online | `bool` | Gibt zurück, ob der Benutzter zur Zeit online ist. (**ACHTUNG:** Hat keinen Wert, bis [[initUser()|User#methoden]] aufgerufen wird)
 Punkte | `int` | Gibt zurück, wie viele Punkte der Benutzter momentan hat. (**ACHTUNG:** Hat keinen Wert, bis [[initUser()|User#methoden]] aufgerufen wird)
 Rang | `string` | Gibt den Rang-namen des Benutzers zurück. (**ACHTUNG:** Hat keinen Wert, bis [[initUser()|User#methoden]] aufgerufen wird)
 Status | `string` | Gibt den Status des Benutzers zurück. (**ACHTUNG:** Hat keinen Wert, bis [[initUser()|User#methoden]] aufgerufen wird)
 UserName | `string` | Gibt den Benutzernamen des Benutzers zurück.

##Methoden
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 getUNameFromID(`int`) | `string` | **[statisch]** Gibt den Benutzernamen eines Benutzers mit der spezifizierten ID zurück
 initUser() | `void` | Initialisiert die [[Eigenschaften|User#eigenschaften]] der Klasse. Kann auch erneut aufgerufen werden um die Werte zu aktualisieren.
 isUserFriendOf([[User|User]], [[User|User]]) | `bool` | **[statisch]** Gibt zurück, ob die beiden [[User|User]] Freunde sind.