> 1. [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]]  
>    1.3. [[Eigenschaften|NotificationObjects#eigenschaften]]
> 2. [[NotificationObjectType (Enum)|NotificationObjects#notificationobjecttype-enum]]
> 3. [[AnimeMangaUpdateObject|NotificationObjects#animemangaupdateobject--inotificationobject]]  
>    3.1. [[Konstruktoren|NotificationObjects#konstruktoren]]   
>    3.3. [[Eigenschaften|NotificationObjectss#eigenschaften-1]]
> 4. [[FriendRequestObject|NotificationObjects#friendrequestobject--inotificationobject]]  
>    4.1. [[Konstruktoren|NotificationObjects#konstruktoren-1]]   
>    4.3. [[Eigenschaften|NotificationObjects#eigenschaften-2]]
> 5. [[NewsObject|NotificationObjects#newsobject--inotificationobject]]  
>    5.1. [[Konstruktoren|NotificationObjects#konstruktoren-2]]   
>    5.3. [[Eigenschaften|NotificationObjects#eigenschaften-3]]
> 6. [[PMObject|NotificationObjects#pmnobject--inotificationobject]]  
>    6.1. [[Konstruktoren|NotificationObjects#konstruktoren-3]]   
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

***

#FriendNotificationEventArgs : _INotificationEventArgs_

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]]

***

#NewsNotificationEventArgs : _INotificationEventArgs_

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]]

***

#PMNotificationEventArgs : _INotificationEventArgs_

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] | siehe [[INotificationObject (Interface)|NotificationObjects#inotificationobject-interface]] 