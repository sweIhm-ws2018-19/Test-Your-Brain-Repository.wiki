### Datenbank Anbindung:

* Datenbank erstellen

Die Datenbank wurde einmalig über die AWS Console erstellt und über die ID mit dem SKill (lambda function) verbunden.

* Daten eingeben

Die Daten in der Datenbank wurden einmalig über die AWS Console eingegeben und enthalten die Fragen unseres SKills. <br>Dazu gehören: 

1. Auswahlmoeglichkeit
2. Frage
3. Hinweis
4. Kategorie
5. Loesung
6. Schwierigkeit
7. Themengebiet

* Daten auslesen

Die Daten können ausgelesen werden und von Alexa ausgegeben werden. 

### Fragen auslesen & stellen:
* Datenbank Infos zu Question mappen

Die Fragen der Datenbank werden zu einem Question-Objekt gemappt und in einer Liste gespeichert. Das passiert beim starten des Skills. Sobald die Kategorie und die Schwierigkeit gewählt wurden, wird aus der Liste eine Teilliste erstellt und enthält nur Fragen einer bestimmten Kategorie und Schwierigkeit. 

* nach beantwortung von Question diese als "Gefragt" bezeichnen (fragen nicht doppelt fragen)

Sobald eine Frage beantwortet wurde, egal ob Richtig oder Falsch, wird diese aus der Liste entfernt. Diese Frage wird in dieser Spielrunde nicht mehr gefragt. 

* Frage wiederholen

Der Spieler kann sich nach dem Stellen der Frage, diese wiederholen lassen. 
Dafür gibt es folgende Auslöser:
_* was
* noch mal
* wiederholung bitte
* Wiederholung
* Wiederhole
* Wiederhole die Frage_

* Hinweis erfragen

Der Spieler kann sich auch helfen lassen indem er nach einem "Hinweis" fragt. 
Dafür gibt es folgende Auslöser:
* Hinweis

### Welche neuen Intents brauchen wir?
* Frage wiederholen
* Lösungshinweis



