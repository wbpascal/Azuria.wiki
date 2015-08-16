> 1. [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]]  
>    1.3. [[Eigenschaften|NotificationObjects#eigenschaften]]
> 2. [[NotificationObjectType (Enum)|NotificationObjects#notificationobjecttype-enum]]
> 3. [[AnimeMangaUpdateObject|NotificationObjects#animemangaupdateobject--inotificationobject]]  
>    3.3. [[Eigenschaften|NotificationObjects#eigenschaften-1]]
> 4. [[FriendRequestObject|NotificationObjects#friendrequestobject--inotificationobject]]     
>    4.3. [[Eigenschaften|NotificationObjects#eigenschaften-2]]
> 5. [[NewsObject|NotificationObjects#newsobject--inotificationobject]]     
>    5.3. [[Eigenschaften|NotificationObjects#eigenschaften-3]]
> 6. [[PMObject|NotificationObjects#pmnobject--inotificationobject]]     
>    6.3. [[Eigenschaften|NotificationObjects#eigenschaften-4]]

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

***

#NewsObject : _INotificationObject_

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]]

***

#PMObject : _INotificationObject_

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] 