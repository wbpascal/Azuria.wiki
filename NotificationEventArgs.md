Die NotificationEventArgs-Klassen werden immer benutzt, wenn von Proxer.me aus eine Benachrichtigung empfangen wird. Im folgenden wird auf jede Klasse genauer eingegangen.

> 1. [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs]]  
>    1.1. [[Konstruktoren|NotificationEventArgs#konstruktoren]]   
>    1.3. [[Eigenschaften|NotificationEventArgs#eigenschaften]]
> 2. [[NotificationEventArgsType (Enum)|NotificationEventArgs]]
> 3. [[AMNotificationEventArgs|NotificationEventArgs#amnotificationeventargs]]  
>    3.1. [[Konstruktoren|NotificationEventArgs#konstruktoren-1]]   
>    3.3. [[Eigenschaften|NotificationEventArgs#eigenschaften-1]]
> 4. [[FriendNotificationEventArgs|NotificationEventArgs#friendnotificationeventargs]]  
>    4.1. [[Konstruktoren|NotificationEventArgs#konstruktoren-2]]   
>    4.3. [[Eigenschaften|NotificationEventArgs#eigenschaften-2]]
> 5. [[NewsNotificationEventArgs|NotificationEventArgs#newsnotificationeventargs]]  
>    5.1. [[Konstruktoren|NotificationEventArgs#konstruktoren-3]]   
>    5.3. [[Eigenschaften|NotificationEventArgs#eigenschaften-3]]
> 6. [[PMNotificationEventArgs|NotificationEventArgs#pmnotificationeventargs]]  
>    6.1. [[Konstruktoren|NotificationEventArgs#konstruktoren-4]]   
>    6.3. [[Eigenschaften|NotificationEventArgs#eigenschaften-4]]

***

#INotificationEventArgs _(Interface)_
##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------


***

#NotificationEventArgsType _(Enum)_
     Name     | Beschreibung
------------- | -------------
 AnimeManga | 
 Friend | 
 News | 
 PrivateMessage | 

***

#AMNotificationEventArgs : _INotificationEventArgs_
##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 AMNotificationEventArgs(`int`) | Der Standard-Konstruktor der Klasse

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs]] 

***

#FriendNotificationEventArgs : _INotificationEventArgs_
##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 NotificationEventArgs(`int`) | Der Standard-Konstruktor der Klasse

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs]]

***

#NewsNotificationEventArgs : _INotificationEventArgs_
##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 NotificationEventArgs(`int`) | Der Standard-Konstruktor der Klasse

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs]]

***

#PMNotificationEventArgs : _INotificationEventArgs_
##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 NotificationEventArgs(`int`) | Der Standard-Konstruktor der Klasse

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Alle geerbten von [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs]] | siehe [[INotificationEventArgs (Interface)|NotificationEventArgs#inotificationeventargs]]