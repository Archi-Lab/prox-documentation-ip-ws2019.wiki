# Frontend Dozentenseite
Im Frontend haben wir uns für zwei Ansichten entschieden. Einmal kann der jeweilige Professor / Dozent sein eigenes Profil sehen und bearbeiten. Außerdem kann der Professor / Dozent seine betreuten Projekte anschauen. Die Ansicht ist ähnlich, wie die der Studentensicht auf das eigene Profil.
## Frontend Dozentenseite (Sicht auf die eigene Profilseite)
![](https://github.com/Archi-Lab/prox-documentation-ip-ws2019/blob/master/Views/Dozentenseite_eigeneAnsicht.JPG)  
(Abb 1: Ansicht für Dozenten / Professoren auf die eigene Profilseite)  
Auf der Dozentenansicht für das eigene Profil hat der Dozent / Professor die Möglichkeit sich kurz vorzustellen. Anschließend werden standartmäßig alle Projekte angezeigt, die der jeweilige Dozent / Professor anbietet oder bereits angeboten hat. Die Projekte können nach Status und Bezeichnung weiter gefiltert werden. Der Dozent / Professor hat hier ebenfalls die Möglichkeit die Projekte zu bearbeiten. Dafür betätigt er den entsprechenden Button. Daraufhin öffnet sich ein Editor, wo die Daten bearbeitet und gespeichert werden können. Ebenso kann er ein Projekt mit einem klick auf das entsprechende Symbol löschen.  
Ein neues Projekt kann oberhalb der Projektliste angelegt werden. Dafür einfach das passende Symbol anklicken und die Daten eingeben.  
Auf der rechten Seite der Ansicht wird der Name, Profilbild und Kontaktinformationen angezeigt. Es war geplant, dass alle Daten bei einer Einwilligung der Datenschutzerklärung von der bisherigen TH - Köln Seite geladen werden. Damit würde der Dozent / Professor Zeit bei der Einrichtung sparen. Jedoch wurde uns kein Zugriff gewehrt (klick [hier](https://github.com/Archi-Lab/prox-documentation-ip-ws2019/wiki/backend#daten-von-der-th-webseite-voreinf%C3%BCgen)). Daher können die Daten auch per Hand eingegeben werden. Genauso können sie auch bearbeitet werden. Mit einem klick auf das Symbol öffnet sich auch hier ein Editor (siehe Abbildung 2). Dort die entsprechenden Daten eingeben und speichern drücken.  
  
![](https://github.com/Archi-Lab/prox-documentation-ip-ws2019/blob/master/Views/Dozentenseite_Profildaten%C3%84ndern_Editor.jpg)  
(Abb 2: Editor um Profildaten zu ändern)
## Frontend Dozentenseite (Sicht auf alle betreuten Projekte mit Aufgaben)  
Diese Anischt ist neu hinzugekommen. Wir sind der Meinung, dass ein Dozent / Professor eine Übersicht für alle betreuten Projekte benötigt. Diese Ansicht ist ähnlich aufgebaut, wie die Ansicht für Studenten auf deren eigene Profilseite.  
Auf der Seite sieht der Dozent / Professor alle Projekte die aktuell laufen. Außerdem sieht er den aktuellen Stand der Projekte, da der Student die jeweiligen Arbeitsschritte als beendet markiert.  
Nach Rücksprache mit den jeweiligen Stakeholdern werden wir diese Ansicht nicht weiter verfolgen. Prox soll nach der Meinung der Stakeholder nur eine Projektbörse sein und nicht die Projekte verwalten.  
# Frontend Studentenseite
In der Studentsicht haben wir uns ebenfalls für zwei Ansichten entschieden. Die erste Ansicht zeigt, wie ein Dozent / Professor und andere Studenten ein Profil sehen. In der zweiten Ansicht sieht man die eigene Profilseite.
## Frontend Studentenseite (Sicht für Professoren / Studenten)
![](https://github.com/Archi-Lab/prox-documentation-ip-ws2019/blob/master/Views/Studentenseite_Profilansicht.JPG)  
(Abb 3: Ansicht für Dozenten / Professoren und anderen Studenten auf die eigene Profilseite)  
Diese Ansicht zeigt das Profil eines Studenten. Der Student kann dort seinen Studiengang und seinen Status ändern. Im Status gibt der Student an, ob er gerade ein Projekt sucht oder nicht auf der Suche ist. Dadurch können die Professoren eine Liste erhalten, wo alle suchenden Studenten enthalten sind.  
Anschließend kann der Student im Feld "Über mich" sich vorstellen. Hier sollte sich der Student kurz vorstellen, sowie Interessengebiete auflisten. Es dient als ersten Anhaltspunkt für Professoren oder anderen Studenten, ob die jeweilige Person zum Projekt passen könnte.  
Im Feld "Qualifikationen" kann der Student seine bisherigen Erfahrungen und Qualifikationen auflisten.  
Zum Schluss der Seite sollten alle abgeschlossenen Projekte des Studenten angezeigt werden. Momentan ist ein Projekt zur Darstellung fest eingebaut in das Profil. Das Feature lässt sich beim momentanen Stand nicht umsetzen, da es keine Verbindung zwischen Studenten und Projekten gibt. Sobald eine Verbindung hergestellt ist, sollte das feste Projekt entfernt werden.  
Auf der rechten Teilseite hat der Student die Chance ein Profilbild und Kontaktinformationen anzugeben.  
Der Student kann seine Profildaten jederzeit ändern. Mit einem klick auf das entsprechende Symbol öffnet sich der Profileditor (siehe Abbildung 4). Hier müssen die Daten eingeben bzw. aus einer Dropdownliste ausgewählt werden. Möchte man die Änderungen speichern, so klickt man auf "Änderungen speichern".  
![](https://github.com/Archi-Lab/prox-documentation-ip-ws2019/blob/master/Views/Studentenseite_Profildaten%C3%84ndern_Editor.jpg)  
(Abb. 4: Profileditor für Studenten)
## Frontend Studentenseite (Sicht auf die eigene Profilseite)
![](https://github.com/Archi-Lab/prox-documentation-ip-ws2019/blob/master/Views/Studentenseite_eigeneAnsicht.JPG)  
(Abb 5: Ansicht für Studenten auf die eigene Profilseite)  
In dieser Ansicht wird der jeweilige Student mit "Hallo" und seinem Namen begrüßt. Anschließend werden alle laufenden Projekte aufgelistet. Jedes laufende Projekt hat einen Titel, wo der Modulname drin steht. Danach kommt ein kurzer prägnanter Satz über das Projekt. Dahinter folgen die Tags zum Projekt.  
Nun wird das Feld in zwei Bereiche gegliedert. Auf der linken Seite stehen die Arbeitsschritte, die der Student selbständig durchstreichen (gilt als erledigt) kann. Dadurch erhält der Student einen Überblick über die bisherige Arbeit und die noch zu erledigen Arbeit. Hinter jedem Arbeitsschritt steht entweder ein Deadline Termin oder die Dauer des Arbeitsschrittes. Auf diese Option können sich die Studenten und der Professor selbständig einigen.  
Auf der rechten Seite steht der nächste Besprechungstermin mit dem jeweiligen Ansprechpartner. Bei den Ansprechpartnern, meistens Professoren oder Dozenten, werden die Kontaktinformationen mit angezeigt.  
Zum Schluss der Ansicht werden alle bereits abgeschlossenen Projekte angezeigt.  
Nach Rücksprache mit den jeweiligen Stakeholdern werden wir diese Ansicht nicht weiter verfolgen. Prox soll nach der Meinung der Stakeholder nur eine Projektbörse sein und nicht die Projekte verwalten.

# Professorsuche
Damit die Profile der Professoren auch gefunden werden, muss es einen Bereich geben, wo man nach den Professoren suchen kann. Dafür wurde im Menübar ein Button "Professoren" eingefügt (siehe Abbildung 6).  
![](https://github.com/Archi-Lab/prox-documentation-ip-ws2019/blob/master/Menuebar_Professorensuche.JPG)  
(Abb 6: Menübar mit Professorensuche)  
Klickt man diesen Button an, so gelangt man auf die Professorensuche.  
![](https://github.com/Archi-Lab/prox-documentation-ip-ws2019/blob/master/Professorensuche.JPG)  
(Abb 7: Professorensuche)  
Auf dieser Seite werden zunächst alle Professoren angezeigt (siehe Abbildung 7). Möchte man nach einem bestimmten Professor suchen, so kann man im Suchfeld einen Teil oder den kompletten Namen eingeben. Dadurch werden die Professoren gefiltert.  
Außerdem gelangt man von hier auf die jeweiligen Profile. Durch einen klick auf "Details" wird man auf die entsprechende Profilseite weitergeleitet.  
  
# Studentensuche
Auch hier wurde im Menübar ein Button "Studenten" eingefügt, damit Studenten gefunden werden können (siehe Abbildung 8).  
![](https://github.com/Archi-Lab/prox-documentation-ip-ws2019/blob/master/Views/Men%C3%BCbar_Studentensuche.JPG)  
(Abb 8: Menübar mit Studentensuche)  
Standardmäßig werden alle Studenten angezeigt. Die suchende Person kann nach Name und Status filtern. Anschließend gelangt man mit einem klick auf "Details" auf die entsprechende Studentenseite.  
![](https://github.com/Archi-Lab/prox-documentation-ip-ws2019/blob/master/Views/Studentensuche.JPG)  
(Abb 9: Studentensuche)

# Neue Klassen
## Student - list
Wie der Name bereits sagt, wird hier die Studentenliste verarbeitet.
## Professor - list
In der Klasse wird die Professorenliste verarbeitet.
## User - profile
In dieser Klasse werden alle User verarbeitet. Beide User laufen in diesem Fall über eine Ansicht.
## User - profile - dialog
Wir haben uns entschieden unterschiedliche Editoren zu erstellen, da ein Professor (User) andere Daten eingibt, als ein Student.
## Student - profile - dialog
Wie bereits oben beschrieben, haben wir uns für unterschiedliche Editoren entschieden. Ein Student kann z.B. sein Studiengang und seinen Status angeben. Dies kann ein Professor nicht.