Mit dieser Klasse lassen sich Konferenzen abrufen und weiterführen.

##Konstruktoren
     Name     | Beschreibung
------------- | -------------
 Conference(`string`, `int`, [[Senpai|Senpai]] | Initialisiert eine Konferenz mit dem angegebenen Titel und ID.

##Events
   Name    | Parameter | Beschreibung
---------- | --------- | ------------
 NeuePM_Raised | [[Conference|Conference]], List\<[[Message|Conference#Message]]\> | Wird aufgerufen wenn eine neue Nachricht in der Konferenz vorhanden ist. (Wird nur abgerufen wenn die [[Aktiv-Eigenschaft|Conference#Eigenschaften]] true ist)
 
##Eigenschaften
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------

##Methoden
   Name    | Rückgabetyp | Beschreibung
---------- | ----------- | ------------