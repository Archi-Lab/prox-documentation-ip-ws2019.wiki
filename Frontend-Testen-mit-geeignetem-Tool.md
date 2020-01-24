# Frontend Testen mit geeignetem Tool
Das Frontend soll automatisiert getestet werden. Hierfür sollen ganze User Stories durchgespielt werden.  
Als Erstes wurde Selenium als Testtool vorgeschlagen. Nach weiteren Recherchen wurden wir auf das Testtool Protractor aufmerksam. In diesem Abschnitt stellen wir beide Tools gegenüber und wählen eins von beiden aus. Gestartet wird mit Selenium.
## Testtool Selenium
## Testtool Protractor
Protractor ist ein End - zu - End Testtool für Angular. Das Werkzeug ist eine Node.js Anwendung, welche auf WebDriverJS basiert. Es verwendet das Test - Framework "Jasmine". Ist man mit JavaScript vertraut, soll man einen leichten Einstieg haben. Das Vorgehen ist ähnlich einfach. Es wird meistens ein Use Case orientiertes Vorgehen durchgeführt. Ist ein Use Case durchgängig testbar, kann mit der Test - Implementierung begonnen werden. Das bedeutet, wenn alle zugehörigen User Stories umgesetzt worden sind.  
Nun werden die technischen Vorraussetzungen gezeigt.  
Zunächst muss die Anwendung lauffähig sein, nur dann kann Protractor die Tests ausführen. Außerdem sollten die Elemente im Projekt gut und logisch mit ID und Name benannt werden.  
Zum Schluss werden Vor- und Nachteile von Protractor ausgelistet.  
Die Nachteile von Proctractor sind:
* keine Recording Funktion
* es gibt Methoden im Framework, die nicht implementiert sind  
  
Die Vorteile von Proctractor sind:
* die Anwendung wird vor dem Start von Tests synchronisiert
* wenn man weiß, wie es geht, dann funktioniert es ganz gut

### Quellen
1. Selenium:
2. Proctractor: [https://www.solvistas.com/blog/wie-funktioniert-e2e-testing-fuer-angular/](https://www.solvistas.com/blog/wie-funktioniert-e2e-testing-fuer-angular/) Stand: Februar 2018, letzte Nutzung: 20.01.2020