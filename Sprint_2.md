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
`
was,
noch mal,
wiederholung bitte,
Wiederholung,
Wiederhole,
Wiederhole die Frage
`

* Hinweis erfragen

Der Spieler kann sich auch helfen lassen indem er nach einem "Hinweis" fragt. 
Dafür gibt es folgende Auslöser:
`Hinweis`
### Ablauf von Frage-beantworten
![Ablaufdiagram](https://github.com/sweIhm-ws2018-19/skillproject-fr-34/blob/master/UML/sprint2Aktivitaetsdiagram.jpg)
<br> (Abb. 4)
Das Diagramm zeigt den Ablauf einer gestellten und beantworteten Frage. Dem Spieler sind aber auch die Optionen gegeben, sich Hinweise oder Lösungsvorschläge anzeigen zu lassen. 


### Probleme und daraus resultierende Änderungen
Wenn es mehrere Intents gibt, die als Auslöser nur einen Slot hinterlegt haben, wird bei Eingabe einer falschen Antwort, also einer Eingabe die in keinem Slot hinterlegt ist, entweder der richtige Slot (Solution), ein falscher Slot(z.B. Category), manchmal der FallBackHandler und manchmal keiner davon ausgelöst. Leider lässt sich dabei kein Muster erkennen und daher nur sehr schlecht darauf reagieren. Wenn es einen "default" Handler gäbe, der nur dann ausgelöst werden würde, wenn kein anderer Slot zutrifft könnte man das Problem damit lösen, nur gibt es keine Umsetzung dieser Funktionalität. Um dieses Problem zu umgehen haben wir nun den Auslöser "Antwort" hinzugefügt. Das ist leider unseren Wissens nach nicht zu vermeiden. Man könnte natürlich das gesamte Konzept des Skills auf Antwortmöglichkeiten ("Wer wird Millionär") umstellen, das bedeutet aber einen extrem Mehraufwand. 

Beispiel zum Beantworten einer Frage: "Wieviele Einwohner hat Deutschland?" Eingbabe: "Antwort Demokratie"

