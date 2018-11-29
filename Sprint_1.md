# Sprint-Ziel
Ziel des Sprints ist es den Skill "test your brain" zu starten, zu beenden und initial die Spieleinstellungen setzen zu können.
Zusätzlich soll sich der Spieler zu Spielbeginn die Spielregeln ausgeben lassen können. 

Die initialen Spieleinstellungen sind Kategorie und Schwierigkeit. Der Spieler muss also vor der ersten Frage Kategorie und Schwierigkeit wählen. Erst danach können Fragen gestellt werden.

Außerdem soll es möglich sein, während des Spiels also vor oder nach einer Frage, die Schwierigkeit oder die Kategorie zu wechseln.

Sobald der Spieler den Skill beendet, wird eine Abschieds Nachricht ausgegeben.

# Zusammenfassung der wesentlichen User Stories
### Initiale Kategorie einstellen
_Als Spieler möchte ich vor dem eigentlichen Spiel einstellen können, aus welcher Kategorie die mir gestellten Fragen sein werden._

![Sequenzdiagram Kategorie](https://github.com/sweIhm-ws2018-19/skillproject-fr-34/blob/master/UML/sequenzdiagram_set_Kategory.png)
_(abb. 1.1)_<br>
Wenn der Spieler eine Kategorie eingibt, so muss diese auch mit einer möglichen Antwort übereinstimmen. Dafür wird die Antwort des Spielers mit dem Enum GameCategory abgeglichen und in der GameLogic gespeichert.<br> 
Sollte der Spieler eine ungültige Kategorie eingegeben haben, so kann der Skill nicht starten, da er in der _canHandle_ Methode abgelehnt wird.<br>
In der canHandle Methode wird mithilfe des GameState Enums überprüft ob die Kategorie erstmals gesetzt werden kann. Der GameState benötigt dafür den Status CONFIG. <br>
Der Intent wird durch eine der folgenden Aussagen gestartet: Politik, Geografie, Geschichte, Sonstiges


### Initiale Schwierigkeit einstellen
_Als Spieler möchte ich vor dem eigentlichen Spiel einstellen können, wie schwierig die mir gestellten Fragen sein werden._

![Sequenzdiagram Schwierigkeit](https://github.com/sweIhm-ws2018-19/skillproject-fr-34/blob/master/UML/sequenzdiagram_set_Difficulty.png)
_(abb. 1.2)_<br>
Wenn der Spieler eine Schwierigkeit eingibt, so muss diese auch mit einer möglichen Antwort übereinstimmen. Vor allem müssen Synonyme wie "einfach", "leicht", "easy" auf eine unserer Vorhandenen Schwierigkeiten gemapt werden. Dafür wird die Antwort des Spielers mit dem Enum GameDifficulty abgeglichen und in der GameLogic gespeichert.<br>
Sollte der Spieler eine ungültige Schwierigkeit eingegeben haben, so kann der Skill nicht starten, da er in der _canHandle_ Methode abgelehnt wird. Falls der Skill doch starten kann, sollten die Schwierigkeitsgrade, der Slot Types aus dem JSON File (de_DE) mit dem Enum GameDifficulty verglichen werden.<br>
In der canHandle Methode wird mithilfe des GameState Enums überprüft ob die Schwierigkeit erstmals gesetzt werden kann. Der GameState benötigt dafür den Status CONFIG.<br>
Der Intent wird durch eine der folgenden Aussagen gestartet: Schwer, sehr Schwer, Hart, Mittel, Normal, Einfach, Easy, Leicht


### Kategorie wechseln
Als Spieler möchte ich selbstständig die Schwierigkeit der Fragen wechseln können._

Dieser Intent ist sehr ähnlich zu _"Initiale Schwierigkeit einstellen"_. Der Unterschied liegt jedoch im Status in dem sich das Spiel aktuell befindet, sowie in den Aussagen um den Intent zu starten. <br>
Der GameState benötigt dafür den Status GAME.<br>
Der Intent wird durch eine der folgenden Aussagen gestartet:  <br>
Wechsele Kategorie zu Politik, <br>
...<br>
Wechsele Kategorie zu Sonstiges

Als Sequenzdiagram sähe es Abbildung 1.1 sehr ähnlich. Lediglich die Rolle InsertCategory würde durch SelectCategoryIntent ersetzt werden.

### Schwierigkeit wechseln
_Als Spieler möchte ich selbstständig die Kategorie der Fragen wechseln können._

Dieser Intent ist sehr ähnlich zu _"Initiale Kategorie einstellen"_. Der Unterschied liegt jedoch im Status in dem sich das Spiel aktuell befindet, sowie in den Aussagen um den Intent zu starten. <br>
Der GameState benötigt dafür den Status GAME.<br>
Der Intent wird durch eine der folgenden Aussagen gestartet: <br>
Wechsele Schwierigkeitsstufe auf leicht, <br>
Wechsele Schwierigkeitsgrad auf leicht, <br>
Wechsele Schwierigkeitsstufe zu leicht, <br>
Wechsele Schwierigkeitsgrad zu leicht <br>
...<br>
Wechsele Schwierigkeitsgrad zu schwer

Als Sequenzdiagram sähe es Abbildung 1.2 sehr ähnlich. Lediglich die Rolle InsertDifficulty würde durch SelectDifficultyIntent ersetzt werden. 

### Spielregeln erklären lassen

_Wenn ich als Spieler den Skill z.B. zum ersten Mal starte möchte ich gerne die Spielregeln erklärt bekommen._

![Aktivitätsdiagram](https://github.com/sweIhm-ws2018-19/skillproject-fr-34/blob/master/UML/Aktivitätsdiagram.png)
(abb. 1.3)

Schon beim Start des Skills wird der Spieler gefragt ob er die Regeln erklärt bekommen möchte. Durch die einfache Eingabe "Ja" oder "Nein" werden anschließend die Regeln erklärt oder auch nicht. Da die Auslöse Begriffe "Ja" und "Nein" eventuell später aber noch öfter gebraucht werden und dabei nicht jedes mal der Intent zum erklären der Regeln erscheinen soll, wird auch noch auf den GameState des GameLogic objekts geachtet. Nur wenn der Status mit Rule übereinstimmt, können die Regeln durch ein einfaches "Ja" erklärt werden.


Die Abbildung 1.3 beschreibt außerdem grob den gesamten Ablauf der Spielkonfiguration und deckt damit fast alle implementierten Funktionalitäten von Sprint 1 ab.

### Spiel abbrechen
_Ich als Spieler möchte das Spiel abbrechen können, wenn ich z.B. keine Lust oder Zeit mehr habe._

Dieser Intent wird durch Befehle wie "stop" oder "beende test your brain" gestartet und beendet den Skill. 
Alexa gibt einen Abschiedsgruß aus und der Skill ist beendet. Weitere Funktionalitäten wie "Score speichern" sollen noch nicht Implementiert sein.