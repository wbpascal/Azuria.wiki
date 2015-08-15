Die Senpai-Klasse ist die Klasse, um die sich das meiste Geschehen dreht. Im folgenden findest du einen kleinen Überblick, wie sich die Klasse verwenden lässt.

**Stand: 15.08.2015, Commit: [30e7c86](https://github.com/InfiniteSoul/massive-octo-wookie/commit/30e7c861fe8a0bf30357334708d63a3d50036e29)**

##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 Senpai()     | Initialisiert eine Senpai-Klasse, die nicht eingeloggt ist.

##Events
   Name    | Parameter | Beschreibung
---------- | --------- | ------------
 AMUpdateNotification_Raised | [[Senpai|Senpai]], [[AMNotificationEventArgs|AMNotificationEventArgs]] | Wird aufgerufen, wenn neue Anime Folgen oder Manga Kapitel vorhanden sind(30 Minuten Intervall).
 FriendNotification_Raised | [[Senpai|Senpai]], [[FriendNotificationEventArgs|FriendNotificationEventArgs]] | Wird aufgerufen, wenn eine neue Freundschaftsanfrage aussteht(30 Minuten Intervall).
 NewsNotification_Raised | [[Senpai|Senpai]], [[NewsNotificationEventArgs|NewsNotificationEventArgs]] | Wird aufgerufen, wenn neue ungelesene News vorhanden sind(30 Minuten Intervall).
 Notification_Raised | [[Senpai|Senpai]], [[NotificationEventArgs|NotificationEventArgs]] | Wird bei allen Benachrichtigungen aufgerufen(30 Minuten Intervall). Außer `UserLoggedOut_Raised`
 PMNotification_Raised | [[Senpai|Senpai]], [[PMNotificationEventArgs|PMNotificationEventArgs]] | Wird aufgerufen, wenn ungelesene Privat Nachrichten vorhanden sind(30 Minuten Intervall).
 UserLoggedOut_Raised | `object`, `EventArgs` | Wird aufgerufen, wenn die Cookies verfallen sind(30 Minuten Intervall).
 
##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 AnimeMangaUpdate | List\<[[AnimeMangaUpdateObject|AnimeMangaUpdateObject]]\>  | Gibt alle Anime und Manga Benachrichtigungen in einer Liste zurück.
 ErrHandler | [[ErrorHandler|ErrorHandler]] | Gibt den Error-Handler zurück, der benutzt wird, um Fehler in Serverantworten zu bearbeiten und frühzeitig zu erkennen.
 FriendRequests | List\<[[FriendRequestObject|FriendRequestObject]]\> | Gibt alle Freundschaftsanfragen in einer Liste zurück.
 LoggedIn | `bool` | Gibt an, ob der Benutzter noch eingeloggt ist, wird aber nicht überprüft (nur durch Timer alle 30 Minuten).
 LoginCookies | `CookieContainer` | Gibt den CookieContainer zurück, der benutzt wird, um Aktionen im eingeloggten Status auszuführen.
 Me | [[User|User]] | Gibt das Profil des Senpais zurück.
 News | List\<[[NewsObject|NewsObject]]\> | Gibt die **letzten 15 News** in einer Liste zurück.
 PrivateMessages | List\<[[PMObject|PMObject]]\> | Gibt alle Privat-Nachricht-Benachrichtigungen in einer Liste zurück.

##Methoden
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 checkLogin() | `bool` | Checkt per API, ob der Benutzer eingeloggt ist.
 initNotifications() | `void` | Initialisiert die Benachrichtigungen. Muss aufgerufen werden, damit die Benachrichtigungen aktiv werden.
 login(string, string) | `bool` | Loggt den Benutzer ein.