Unser Programm kann für Automaten in Fast-Food-Restaurants verwendet werden, um ein schnelleres und angenehmeres Bestellen zu ermöglichen. Es erlaubt den Kunden an einem Automaten zu bestellen, den Köchen die Bestellungen leicht zu überblicken und dem Inhaber des Restaurants die Speisekarte zu verändern.  
Das Programm wurde von uns mit dem MinGW-Compiler kompiliert. Wir haben ausschließlich mit Windows 10 gearbeitet. Daher können wir nicht garantieren, dass das Programm auf anderen Betriebssystemen funktioniert. Es wurden nur die Bibliotheken "iostream" und "iomanip" verwendet.  
Das Programm richtet sich an drei Personengruppen:  
-Der Inhaber des Programms soll in der Lage sein die Speisekarte nach belieben zu ändern. Außerdem soll er in der Lage sein, eine Rabattaktion zu starten, bei der alle Preise automatisch um 20% reduziert werden. Dies bietet sich vor allem an Aktionstagen an. Dieser komplette Teil des Programms soll durch ein Passwort geschützt werden, um zu vermeiden, dass Unbefugte die Preise ändern.   
-Der Kunde soll in der Lage sein am Automaten Bestellungen abzugeben, um nicht in einer Schlange warten zu müssen. Dazu wird dem Kunden die Speisekarte angezeigt. Nachdem der Kunde seine Bestellung eingegeben hat, wird er gefragt, ob er das richtige ausgewählt hat, oder ob er seine Bestellung korrigieren will. Außerdem wird der Gesamtpreis berechnet und auf dem Bildschirm angezeigt.  
-Dem Koch sollen alle Bestellungen angezeigt werden. Jede Bestellung hat einen Status (z.B. "in Bearbeitung" oder "Bestellt"), der von dem Koch geändert werden kann. Die Bestellungen werden nach diesem Status sortiert und beendete Bestellungen können gelöscht werden.  

Das Programm kann folgendermaßen benutzt werden:  
Wenn das Programm gestartet wird, befindet sich der Nutzer zunächst in dem Teil des Programms, dass sich an den Chef richtet. Daher wird als erstes das Passwort abgefragt. Das Passwort lautet "passwort". Dass das korrekte Passwort auf dem Bildschirm angezeigt wird, ist selbstverständlich nur dafür da, dass Sie auf das Programm zugreifen können. In einem tatsächlichem Programm, würde diese Zeile natürlich gelöscht werden.  
![2waswollensietun](https://user-images.githubusercontent.com/49682414/61992964-815c3500-b065-11e9-9dd4-6e51e80df488.jpg)
Danach erreichen Sie das Hauptmenü des Chefs. Sie können durch das Menü navigieren, indem Sie die entsprechende Zahl in der Eingabezeile eingeben. Bevor das Programm sinnvoll verwendet werden kann, sollte eine Speisekarte erstellt werden. Geben Sie hierfür eine "2" ein und geben Sie danach Namen und Preise für die fünf Speisen auf der Speisekarte ein. Bei den Namen dürfen keine Leerzeichen verwendet werden.   
![6preisbearbeiten](https://user-images.githubusercontent.com/49682414/61993022-237c1d00-b066-11e9-8553-9c08b3fe2e43.jpg)  
Mit "1" lässt sich das Menü zur Kontrolle auf dem Bildschirm anzeigen. Mit "3" kann das Passwort geändert werden. Mit "4" kann die Rabattaktion aktiviert werden. Ist die Rabattaktion aktiviert, werden alle Preise automatisch um 20% reduziert.  
![aktion](https://user-images.githubusercontent.com/49682414/61993080-b3ba6200-b066-11e9-86f9-883262bd8ed1.jpg)   
Sind Sie mit allen Einstellungen zufrieden, können Sie mit "5" das Menü des Chefs verlassen.  

Dann erreichen Sie das Menü des Kunden. Hier können Sie entscheiden, was Sie bestellen möchten. Hierfür geben Sie die Zahl ein, die zu der Speise gehört, für die Sie sich entschieden haben. Wenn Sie fertig sind, können Sie Ihre Bestellung mit "6" beenden.  
Anschließend wird die Bestellung und der Gesamtpreis angezeigt. Danach wird der Kunde gefragt, ob die Bestellung so richtig ist. Wenn die Bestellung richtig ist, wird sich bei dem Kunden bedankt. Wenn die Bestellung nicht richtig ist, kann sie erneut eingegeben werden.  
![13neubestellung](https://user-images.githubusercontent.com/49682414/61993109-29263280-b067-11e9-8208-44acdac2e22c.jpg)   
Dieser Prozess wird fünf mal durchgeführt, um fünf verschiedene Kunden zu simulieren.  
Die Bestellungsliste wird an den Koch weitergereicht.  

Nachdem Kunden am Automat bestellt haben, kann der Koch auf diese Daten zugreifen.  
Zunächst werden die fünf Bestellungen auf der Bestellungsliste angezeigt, damit der Koch auf einem Blick erkennen kann, was er kochen soll.  
Danach wird der Koch gefragt, ob er den Zustand ändern will.  
Es gibt drei verschiedene angezeigte Zustände: 1="Bestellt", 2="in Bearbeitung" und 0="abholbar".
Hier kann der Koch den Zustand ändern, wenn er gerade angefangen hat, zu kochen oder schon fertig ist.  
Wenn man den Zustand ändern will, muss man bei der Frage "1" eingeben. Dann wird man gefragt, welche Bestellung in welchen Zustand gesetzt werden soll.  
Der Koch wird immer weiter gefragt, bis er keinen Zustand mehr ändern will, d.h. bis bei der Frage „Zustand ändern?“ eine "2" eingegeben wird.  
![zustand](https://user-images.githubusercontent.com/49682414/61993156-ced9a180-b067-11e9-935d-f26e05094dd4.jpg)
Danach werden die Bestellungen automatisch nach dem Zustand sortiert, damit der Koch auf einem Blick gut sehen, was er noch kochen soll.  
Reihenfolge: In Bearbeitung(vorne)-> Bestellt -> Abholbar(unten)  
Beendete Bestellungen werden von der Liste gelöscht. Stattdessen wird unter der Liste eine Meldung angezeigt, dass die Bestellung abholbar ist, damit sich der Koch besser auf die ausstehenden Bestellungen konzentrieren kann und der Kunde merkt, dass seine Bestellung komplett fertig ist.