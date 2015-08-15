Mit dieser Klasse lassen sich Konferenzen abrufen und weiterführen.

##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 Conference(`string`, `int`, [[Senpai|Senpai]]) | Initialisiert eine Konferenz mit dem angegebenen Titel und ID. [[Senpai|Senpai]] muss eingeloggt sein.

##Events
   Name    | Parameter | Beschreibung
---------- | --------- | ------------
 NeuePM_Raised | [[Conference|Conference]], List\<[[Message|Conference#message]]\> | Wird aufgerufen wenn eine neue Nachricht in der Konferenz vorhanden ist. (Wird nur abgerufen wenn die [[Aktiv-Eigenschaft|Conference#eigenschaften]] true ist)
 
##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 Aktiv | `bool` | Gibt einen Wert an, ob die Privatnachrichten in einem bestimmten Intervall abgerufen werden, oder legt diesen fest.
 ID | `int` | Gibt die ID der Konferenz zurück.
 Nachrichten | List\<[[Message|Conference#message]]\> | Gibt die letzten Nachrichten in der Konferenz zurück.
 Teilnehmer | List\<[[User|User]]\> | Gibt alle Teilnehmer der Konferenz zurück. ([[initConference()|Conference#methoden]] muss dafür zunächst einmal aufgerufen werden)
 Titel | `string` | Gibt den Titel der Konferenz zurück.

##Methoden
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------
 initConference() | `void` | Initialisiert die Konferenz.
 sendeNachricht(`string`) | `void` | Sendet eine Nachricht in die Konferenz.


#Message
Die Message-Klasse repräsentiert die einzelnen Nachrichten in der Konferenz.

##Konstruktoren
     Name     | Beschreibung
------------- | -------------

##Events
   Name    | Parameter | Beschreibung
---------- | --------- | ------------
 
##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------

##Methoden
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------