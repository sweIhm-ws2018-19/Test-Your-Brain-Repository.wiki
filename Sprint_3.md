## Sitzungsprotokoll am 21.12.2018
* Fragen werden mit Antwortmöglichkeiten ausgegeben A, B oder C
* Kategorien und Schwierigkeit werden mit Wähle Schwierigkeit/Kategorie [xyz] ausgewählt
* Soundeffekt soll nach Beantworten ausgegeben werden
* Score soll nur Anzahl an Richtiger Fragen bzw. Anzahl gefragter Fragen (immer 10 Fragen) abspeichern
* Bei früherem Verlassen Anzahl an Richtiger Fragen abspeichern Bsp: Ich beende den Skill nach 5 Fragen -> 3 davon waren richtig -> speichere Score 3/10
* Nach 10 Fragen neu spielen?
* Alexa soll nach Highscore gefragt werden können.

- - -

# Sprint 3 Ergebnisse

* Der Spieler muss sich ab jetzt für Antwort a, b oder c entscheiden und "antwort a", "antwort b" oder "antwort c" antworten um die vorgeschlagene Antwortmöglichkeit zu wählen. 
* Es wird ein Soundeffekt abgespielt sobald eine Antwort gewählt wurde.
* Erreichte Punkte werden nach 10 Fragen oder bei beenden des Spiels in Dynamo DB abgespeichert.
* Die erreichten Punkte der letzten 3 Runden können jederzeit abgefragt werden

# Klassendiagramm wurde überarbeitet

![Klassendiagram.jpg](https://raw.githubusercontent.com/sweIhm-ws2018-19/Test-Your-Brain-Repository/master/docs/classdiagram.jpg)

#Punktzahl Auslesen

[PunkzahlAuslesen.png](https://raw.githubusercontent.com/sweIhm-ws2018-19/Test-Your-Brain-Repository/master/UML/PunktzahlAuslesen.png)

#Punktzahl Abspeichern

[PunkzahlSpeichern(1).png](https://raw.githubusercontent.com/sweIhm-ws2018-19/Test-Your-Brain-Repository/master/UML/PunktzahlSpeichern(1).png)
