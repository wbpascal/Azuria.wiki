Mit dieser Klasse lassen sich Konferenzen abrufen und weiterführen. Ein Beispiel, wie man diese Klasse benutzten kann wird in Kürze hochgeladen.

> 1. [[Konstruktoren|Conference#konstruktoren]]
> 2. [[Events|Conference#events]]
> 3. [[Eigenschaften|Conference#eigenschaften]]
> 4. [[Methoden|Conference#methoden]]
> 5. [[Message-Klasse|Conference#message]]  
>    5.1. [[Konstruktoren|Conference#konstruktoren-1]]  
>    5.2. [[Action (Enumeration)|Conference#action-enumeration]]  
>    5.3. [[Eigenschaften|Conference#eigenschaften-1]]


***

##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 Conference(`int`, [[Senpai|Senpai]]) | Initialisiert eine Konferenz mit dem angegebenen Titel und ID. [[Senpai|Senpai]] muss eingeloggt sein.

##Events
   Name    | Parameter | Beschreibung
---------- | --------- | ------------
 NeuePM_Raised | [[Conference|Conference]], List\<[[Message|Conference#message]]\> | Wird aufgerufen wenn eine neue Nachricht in der Konferenz vorhanden ist. (Wird nur abgerufen wenn die [[Aktiv-Eigenschaft|Conference#eigenschaften]] true ist)
 
##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Aktiv | `bool` | Gibt einen Wert an, ob die Privatnachrichten in einem bestimmten Intervall abgerufen werden, oder legt diesen fest.
 ID | `int` | Gibt die ID der Konferenz zurück.
 Leiter | [[User|User]] | Gibt den Leiter der Konferenz zurück ([[initConference()|Conference#methoden]] muss dafür zunächst einmal aufgerufen werden)
 Nachrichten | List\<[[Message|Conference#message]]\> | Gibt die letzten Nachrichten in der Konferenz zurück.
 Teilnehmer | List\<[[User|User]]\> | Gibt alle Teilnehmer der Konferenz zurück. ([[initConference()|Conference#methoden]] muss dafür zunächst einmal aufgerufen werden)
 Titel | `string` | Gibt den Titel der Konferenz zurück. ([[initConference()|Conference#methoden]] muss dafür zunächst einmal aufgerufen werden)

##Methoden
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 alsUngelesenMarkieren() | `bool` | Markiert die Konferenz als ungelesen und gibt zurück, ob dies erfolgreich war.
 blockEntfernen() | `bool` | Entblockt die Konferenz und gibt zurück, ob dies erfolgreich war.
 blockHinzufuegen() | `bool` | Blockiert die Konferenz und gibt zurück, ob dies erfolgreich war.
 favoritEntfernen() | `bool` | Entfernt die Konferenz aus den Favoriten und gibt zurück, ob dies erfolgreich war.
 favoritHinzufuegen() | `bool` | Markiert die Konferenz als Favorit und gibt zurück, ob dies erfolgreich war.
 initConference() | `void` | Initialisiert die Konferenz.
 sendeNachricht(`string`) | `void` | Sendet eine Nachricht in die Konferenz und gibt zurück, ob dies erfolgreich war.


***

#Message
Die Message-Klasse repräsentiert die einzelnen Nachrichten in der Konferenz.

##Konstruktoren
     Name     | Beschreibung
------------- | -------------
Message([[User|User]], `int`, `string`, `int`, [[Action|Conference#action-enumeration]]) | Initialisiert eine Nachricht mit dem angegebenen Senden, der Nachrichten-ID, dem Inhalt der Nachricht, das Datum der Nachricht als Unix-Zeitpunkt und die [[Action|Conference#action-enumeration]], die die Nachricht ausführt.
Message([[User|User]], `int`, `string`, `System.DateTime`, [[Action|Conference#action-enumeration]]) | Initialisiert eine Nachricht mit dem angegebenen Senden, der Nachrichten-ID, dem Inhalt der Nachricht, das Datum der Nachricht als `System.DateTime` und die [[Action|Conference#action-enumeration]], die die Nachricht ausführt.

##Action (Enumeration)
     Name     | Beschreibung
------------- | -------------
 AddUser | Die Nachricht fügt einen [[User|User]] der Konferenz hinzu.
 GetAction | Wenn der Server direkt per Antwort etwas dem Benutzter mitteilt. **Bsp.** der Befehl "/leader".
 NoAction | Die Nachricht besitzt keine besondere [[Action|Conference#action-enumeration]].
 RemoveUser | Die Nachricht entfernt einen [[User|User]] aus der Konferenz.
 SetLeader | Die Nachricht setzt den Leiter der Konferenz.
 SetTopic | Die Nachricht setzt das Thema der Konferenz.
 
##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Aktion | [[Action|Conference#action-enumeration]] | Gibt die [[Action|Conference#action-enumeration]], die an die Nachricht gebunden ist zurück.
 Nachricht | `string` | Gibt den Inhalt der Nachricht zurück.
 NachrichtID | `int` | Gibt die ID der Nachricht zurück.
 Sender | [[User|User]] | Gibt den [[User|User]] zurück, der die Nachricht gesendet hat.
 TimeStamp | `System.DateTime` | Gibt das Datum der Nachricht zurück.