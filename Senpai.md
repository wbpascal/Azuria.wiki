Die Senpai-Klasse ist die Klasse, um die sich das meiste Geschehen dreht. Im folgenden findest du einen kleinen Überblick, wie sich die Klasse verwenden lässt.

> 1. [[Konstruktoren|Senpai#konstruktoren]]
> 2. [[Events|Senpai#events]]
> 3. [[Eigenschaften|Senpai#eigenschaften]]
> 4. [[Methoden|Senpai#methoden]]


***

##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 Senpai()     | Initialisiert eine Senpai-Klasse, die nicht eingeloggt ist.

##Events
   Name    | Parameter | Beschreibung
---------- | --------- | ------------
 AMUpdateNotification_Raised | [[Senpai|Senpai]], [[AMNotificationEventArgs|NotificationEventArgs#amnotificationeventargs--inotificationeventargs]] | Wird aufgerufen, wenn neue Anime Folgen oder Manga Kapitel vorhanden sind(15 Minuten Intervall).
 FriendNotification_Raised | [[Senpai|Senpai]], [[FriendNotificationEventArgs|NotificationEventArgs#friendnotificationeventargs--inotificationeventargs]] | Wird aufgerufen, wenn eine neue Freundschaftsanfrage aussteht(15 Minuten Intervall).
 NewsNotification_Raised | [[Senpai|Senpai]], [[NewsNotificationEventArgs|NotificationEventArgs#newsnotificationeventargs--inotificationeventargs]] | Wird aufgerufen, wenn neue ungelesene News vorhanden sind(15 Minuten Intervall).
 Notification_Raised | [[Senpai|Senpai]], [[INotificationEventArgs|NotificationEventArgs#inotificationeventargs-interface]] | Wird bei allen Benachrichtigungen aufgerufen(15 Minuten Intervall). Außer `UserLoggedOut_Raised`
 PMNotification_Raised | [[Senpai|Senpai]], [[PMNotificationEventArgs|NotificationEventArgs#pmnotificationeventargs--inotificationeventargs]] | Wird aufgerufen, wenn ungelesene Privat Nachrichten vorhanden sind(15 Minuten Intervall).
 UserLoggedOut_Raised | `object`, `System.EventArgs` | Wird aufgerufen, wenn die Cookies verfallen sind(30 Minuten Intervall).
 
##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 AnimeMangaUpdate | List\<[[AnimeMangaUpdateObject|NotificationObjects#animemangaupdateobject--inotificationobject]]\>  | Gibt alle Anime und Manga Benachrichtigungen in einer Liste zurück.
 FriendRequests | List\<[[FriendRequestObject|NotificationObjects#friendrequestobject--inotificationobject]]\> | Gibt alle Freundschaftsanfragen in einer Liste zurück.
 LoggedIn | `bool` | Gibt an, ob der Benutzter noch eingeloggt ist, wird aber nicht immer überprüft (nur durch Timer alle 30 Minuten).
 LoginCookies | `System.Net.CookieContainer` | Gibt den CookieContainer zurück, der benutzt wird, um Aktionen im eingeloggten Status auszuführen.
 Me | [[User|User]] | Gibt das Profil des Senpais zurück.
 News | List\<[[NewsObject|NotificationObjects#newsobject--inotificationobject]]\> | Gibt die **letzten 15 News** in einer Liste zurück.
 PrivateMessages | List\<[[PMObject|NotificationObjects#pmobject--inotificationobject]]\> | Gibt alle Privat-Nachricht-Benachrichtigungen in einer Liste zurück.

##Methoden
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 checkLogin() | `bool` | Checkt per API, ob der Benutzer eingeloggt ist.
 forcePropertyReload() | `void` | Nach dem Aufruf, wenn eine Eigenschaft aufgerufen wird, wird dessen Wert aktualisiert.
 getAllConferences() | List\<[[Conference|Conference]]\> | Gibt alle Konferenzen des Senpais zurück. **ACHTUNG:** Bei den Konferenzen muss noch initConference() aufgerufen werden!
 initNotifications() | `void` | Initialisiert die Benachrichtigungen. Muss aufgerufen werden, damit die Benachrichtigungen aktiv werden.
 login(string, string) | `bool` | Loggt den Benutzer ein.
 forcePropertyReload() | `void` | Wenn man unbedingt möchte, dass die Eigenschaften aktualisiert werden.