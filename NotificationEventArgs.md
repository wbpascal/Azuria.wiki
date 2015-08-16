Die NotificationEventArgs-Klassen werden immer benutzt, wenn von Proxer.me aus eine Benachrichtigung empfangen wird. Im folgenden wird auf jede Klasse genauer eingegangen.

> 1. [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs-interface]]  
>    1.3. [[Eigenschaften|NotificationEventArgs#eigenschaften]]
> 2. [[NotificationEventArgsType (Enum)|NotificationEventArgs#notificationeventargstype-enum]]
> 3. [[AMNotificationEventArgs|NotificationEventArgs#amnotificationeventargs--inotificationeventargs]]  
>    3.1. [[Konstruktoren|NotificationEventArgs#konstruktoren]]   
>    3.3. [[Eigenschaften|NotificationEventArgs#eigenschaften-1]]
> 4. [[FriendNotificationEventArgs|NotificationEventArgs#friendnotificationeventargs--inotificationeventargs]]  
>    4.1. [[Konstruktoren|NotificationEventArgs#konstruktoren-1]]   
>    4.3. [[Eigenschaften|NotificationEventArgs#eigenschaften-2]]
> 5. [[NewsNotificationEventArgs|NotificationEventArgs#newsnotificationeventargs--inotificationeventargs]]  
>    5.1. [[Konstruktoren|NotificationEventArgs#konstruktoren-2]]   
>    5.3. [[Eigenschaften|NotificationEventArgs#eigenschaften-3]]
> 6. [[PMNotificationEventArgs|NotificationEventArgs#pmnotificationeventargs--inotificationeventargs]]  
>    6.1. [[Konstruktoren|NotificationEventArgs#konstruktoren-3]]   
>    6.3. [[Eigenschaften|NotificationEventArgs#eigenschaften-4]]

***

#INotificationEventArgs _(Interface)_
##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 NotificationCount | `int` | Gibt die Anzahl der Benachrichtigungen zurück.
 Type | [[NotificationEventArgsType|NotificationEventArgs#notificationeventargstype-enum]] | Gibt den Typ der Benachrichtigung zurück.

***

#NotificationEventArgsType _(Enum)_
     Name     | Beschreibung
------------- | -------------
 AnimeManga | Repräsentiert [[AMNotificationEventArgs|NotificationEventArgs#amnotificationeventargs--inotificationeventargs]].
 Friend | Repräsentiert [[FriendNotificationEventArgs|NotificationEventArgs#friendnotificationeventargs--inotificationeventargs]].
 News | Repräsentiert [[NewsNotificationEventArgs|NotificationEventArgs#newsnotificationeventargs--inotificationeventargs]].
 PrivateMessage | Repräsentiert [[PMNotificationEventArgs|NotificationEventArgs#pmnotificationeventargs--inotificationeventargs]].

***

#AMNotificationEventArgs : _INotificationEventArgs_
##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 AMNotificationEventArgs(`int`, [[Senpai|Senpai]]) | Der Standard-Konstruktor der Klasse.

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs-interface]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs-interface]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs-interface]] 
 Benachrichtigungen | List\<[[AnimeMangaUpdateObject|NotificationObjects]]\> | Gibt alle Benachrichtigungs-Objekte der bestimmten Klasse zurück (egal ob sie mit dem Event zusammenhängen oder schon älter sind). 

***

#FriendNotificationEventArgs : _INotificationEventArgs_
##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 NotificationEventArgs(`int`, [[Senpai|Senpai]]) | Der Standard-Konstruktor der Klasse.

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs-interface]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs-interface]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs-interface]] 
 Benachrichtigungen | List\<[[FriendRequestObject|NotificationObjects]]\> | Gibt alle Benachrichtigungs-Objekte der bestimmten Klasse zurück (egal ob sie mit dem Event zusammenhängen oder schon älter sind). 

***

#NewsNotificationEventArgs : _INotificationEventArgs_
##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 NotificationEventArgs(`int`, [[Senpai|Senpai]]) | Der Standard-Konstruktor der Klasse.

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs-interface]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs-interface]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs-interface]] 
 Benachrichtigungen | List\<[[NewsObject|NotificationObjects]]\> | Gibt alle Benachrichtigungs-Objekte der bestimmten Klasse zurück (egal ob sie mit dem Event zusammenhängen oder schon älter sind). 

***

#PMNotificationEventArgs : _INotificationEventArgs_
##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 NotificationEventArgs(`int`, [[Senpai|Senpai]]) | Der Standard-Konstruktor der Klasse.

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs-interface]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs-interface]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs-interface]] 
 Benachrichtigungen | List\<[[PMObject|NotificationObjects]]\> | Gibt alle Benachrichtigungs-Objekte der bestimmten Klasse zurück (egal ob sie mit dem Event zusammenhängen oder schon älter sind). 