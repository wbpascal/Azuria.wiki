In den NotificationObject-Klassen stehen alle genaueren Informationen zu den jeweiligen Benachrichtigungen.

> 1. [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]]  
>    1.1. [[Eigenschaften|NotificationObjects#eigenschaften]]
> 2. [[NotificationObjectType (Enum)|NotificationObjects#notificationobjecttype-enum]]
> 3. [[AnimeMangaUpdateObject|NotificationObjects#animemangaupdateobject--inotificationobject]]  
>    3.1. [[Eigenschaften|NotificationObjects#eigenschaften-1]]
> 4. [[FriendRequestObject|NotificationObjects#friendrequestobject--inotificationobject]]     
>    4.1. [[Eigenschaften|NotificationObjects#eigenschaften-2]]  
>    4.2. [[Methoden|NotificationObjects#methoden]]
> 5. [[NewsObject|NotificationObjects#newsobject--inotificationobject]]     
>    5.1. [[Eigenschaften|NotificationObjects#eigenschaften-3]]
> 6. [[PMObject|NotificationObjects#pmnobject--inotificationobject]]   
>    6.2. [[PMType (Enum)|NotificationObjects#pmtype-enum]]  
>    6.1. [[Eigenschaften|NotificationObjects#eigenschaften-4]]

***

#INotificationObject _(Interface)_
##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Message | `string` | Gibt die Nachricht der aktuellen Benachrichtigung zurück.
 Type | [[NotificationObjectType|NotificationObjects#notificationobjecttype-enum]] | Gibt den Typ der Benachrichtigung zurück.

***

#NotificationObjectType _(Enum)_
     Name     | Beschreibung
------------- | -------------
 AnimeManga | Repräsentiert [[AnimeMangaUpdateObject|NotificationObjects#amnotificationeventargs--inotificationobject]].
 Friend | Repräsentiert [[FriendRequestObject|NotificationObjects#friendnotificationeventargs--inotificationobject]].
 News | Repräsentiert [[NewsObject|NotificationObjects#newsnotificationeventargs--inotificationobject]].
 PrivateMessage | Repräsentiert [[PMObject|NotificationObjects#pmnotificationeventargs--inotificationobject]].

***

#AnimeMangaUpdateObject : _INotificationObject_

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] 
 ID | `int` | Gibt die ID von dem Anime/Manga zurück, zu dem die Benachrichtigung gehört.
 Link | `System.Uri` | Gibt den Link zu dem Anime/Manga zurück, zu dem die Benachrichtigung gehört.
 Name | `string` | Gibt den Namen des Anime/Manga zurück, zu dem die Benachrichtigung gehört.
 Number | `int` | Gibt die Nummer der Episode/des Kapitels zurück, die in der Benachrichtigung erwähnt wird. 

***

#FriendRequestObject : _INotificationObject_

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]]
 Date | `System.DateTime` | Gibt das Datum der Freundschaftsanfrage zurück.
 Description | `string` | Gibt die aktuelle Beschreibung des Benutzers zurück, die du in deinem Profil festgelegt hast. **(ACHTUNG: Dies kann auch nicht vorhanden sein)**
 ID | `int` | Gibt dir ID zurück von demjenigem, der dir die Freundschaftsanfrage gesendet hat.
 Online | `bool` | Gibt an, ob der Benutzer aktuell online ist.
 UserName | `string` | Gibt den Benutzername zurück von demjenigem, der dir die Freundschaftsanfrage gesendet hat.

##Methoden
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 acceptRequest() | `bool` | Akzeptiert die Freundschaftsanfrage und gibt zurück, ob die Aktion erfolgreich war.
 denyRequest() | `bool` | Lehnt die Freunschaftsanfrage ab und gibt zurück, ob die Aktion erfolgreich war.
 editDescription(`string`) | `bool` | Ändert die Beschreibung des Benutzers in deinem Profil und gibt zurück, ob die Aktion erfolgreich war.

***

#NewsObject : _INotificationObject_

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]]
 catid | `int` | Gibt die ID der Kategorie, in der sich die News befindet, zurück.
 catname | `string` | Gibt den Namen der Kategorie, in der sich die News befindet, zurück.
 description | `string` | Gibt eine Kurzbeschreibung der News zurück.
 hits | `int` | Gibt die Aufrufe der News zurück.
 image_id | `string` | Gibt die Bild-ID der News zurück.
 image_style | `string` | Gibt Angaben zum CSS-Style des Bildes zurück.
 nid | `int` | Gibt die News-ID zurück.
 posts | `int` | Gibt die Anzahl der Kommentare zurück.
 subject | `string` | Gibt die Überschrift der News zurück.
 thread | `int` | Gibt die Thread-ID zurück.
 time | `long` | Gibt den Zeitpunkt der News als Unix Timestamp zurück.
 uid | `int` | Gibt die ID des Authors zurück.
 uname | `string` | Gibt den Benutzernamen des Authors zurück.

***

#PMObject : _INotificationObject_

##PMType _(Enum)_
     Name     | Beschreibung
------------- | -------------
 Benutzer | Beschreibt eine Private Nachricht, die aus einer Unterhaltung stammt, die keine Konferenz ist.
 Konferenz | Beschreibt eine Private Nachricht, die aus einer Konferenz stammt.

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] 
 ConferenceTitle | `string` | Gibt den Titel der Konferenz zurück, aus der die Nachricht stammt. **Nur beschrieben, wenn MessageType == PMType.Konferenz**
 ID | `int` | Gibt die ID der Konferenz zurück.
 MessageType | [[PMType|NotificationObjects#pmtype-enum]] | Gibt den Typen der Privaten Nachricht zurück.
 TimeStamp | `System.DateTime` | Gibt die Uhrzeit des Empfangs der Privaten Nachricht zurück, aber ohne Uhrzeit.
 UserName | `string` | Gibt den Benutzernamen des Senders zurück. **Nur beschrieben, wenn MessageType == PMType.Benutzer**