Die Senpai-Klasse ist die Klasse, um die sich das meiste Geschehen dreht. Im folgenden findest du einen kleinen Überblick, wie sich die Klasse verwenden lässt.

**Stand: 15.08.2015**

##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 Senpai()     | Initialisiert eine Senpai-Klasse, die nicht eingeloggt ist.

##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 AnimeMangaUpdate | `List<AnimeMangaUpdateObject>` | Gibt alle Anime und Manga Benachrichtigungen in einer Liste zurück.
 ErrHandler | `ErrorHandler` | Gibt den Error-Handler zurück, der benutzt wird, um Fehler in Serverantworten zu bearbeiten und frühzeitig zu erkennen.
 FriendRequests | `List<FriendRequestObject>` | Gibt alle Freundschaftsanfragen in einer Liste zurück.
 LoggedIn | `bool` | Gibt an, ob der Benutzter noch eingeloggt ist, wird aber nicht überprüft (nur durch Timer alle 30 Minuten).
 LoginCookies | `CookieContainer` | Gibt den CookieContainer zurück, der benutzt wird, um Aktionen im eingeloggten Status auszuführen.
 Me | `User` | Gibt das Profil des Senpais zurück.
 News | `List<NewsObject>` | Gibt die **letzten 15 News** in einer Liste zurück.
 PrivateMessages | `List<PMObject>` | Gibt alle Privat-Nachricht-Benachrichtigungen in einer Liste zurück.

##Methoden
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 checkLogin() | `bool` | Checkt per API, ob der Benutzer eingeloggt ist.
 initNotifications() | `void` | Initialisiert die Benachrichtigungen. Muss aufgerufen werden, damit die Benachrichtigungen aktiv werden.
 login(string, string) | `bool` | Loggt den Benutzer ein.