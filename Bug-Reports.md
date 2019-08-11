## Bug-Report (Dennis, Reimann)
## Revision:

Bug: 666557fe6e059988472604a93c5643a1a30c57e4

Bugfix: dc9945592983a4e580aed5d069e51746959ffb97

## Erwartetes Verhalten:

Nur die Eingabe des korrekten Passwortes wird akzeptiert.

## Beschreibung des Fehlers:

Es wird auch akzeptiert, wenn nur der Anfang des korrekten Passwortes eingegeben wird. Zum Beispiel wird "pa" anstelle von "passwort" akzeptiert.

## Reproduktion des Fehlers:

Starten des Programms,

Eingabe eines Strings, der der Anfang des Wortes "passwort" ist (z.B "p", "pa", "pas", etc.)

## Mögliche Lösungen:

Der Vergleich der Eingabe und des korrekten Passwortes wird erst beendet, wenn beide Strings zuende sind.

## Bug-Report (Hye Lin, Kim)
## Revision:

Bug: 0b8f28079c899b4054dc14935331858284183d71

Bugfix: a943c7d64b08ee715628600a124f3f2c05110e5b

## Erwartetes Verhalten:

Der Gesamtpreis wird richtig berechnet.

## Beschreibung des Fehlers:

Gesamtpreis ist die Summe des Preis1 und Preis2 und Preis von der letzte Bestellung .
z.B) Bestellte Produkt essen1 (1Stück), essen2 (1Stück)  
Gesamtpreis=Preis des essen1 + Preis des essen2 + Preis von der letzte Bestellung 

	    =1.00+1.00+1.00

	    =3.00 

## Reproduktion des Fehlers:

-Öffnen des Programms,

-Bestellungsprodukte eingeben,

-Stückzahl eingeben,

-Bestellung durch Eingabe einer 6 beenden.

## Mögliche Lösungen:

Die Klammer in Zeile 31 wird in Zeile 47 verschoben.

Gesmatpreis=Preis des essen1 + Preis des essen2

	    =1.00+1.00
		
	    =2.00

## Bug-Report (Hwimin, Kang)
## Revision:

Bug: 8a37c296c0207b3aef95deeff3f5ce6082a4068c

Bugfix: 28448f110bce94bb904846cd6bae12aee2243891

## Erwartetes Verhalten:

Bei Eingabe einer "2" soll nicht mehr nachgefragt werden, ob man den Zustand ändern möchte.

## Beschreibung des Fehlers:

Der Nutzer wird immer weiter gefragt, ob er den Zustand ändern möchte, obwohl er eine "2" eingegeben hat.

Ursprünglich war geplant, dass der Nutzer einen char-Wert "Y" oder "N" eingibt.

Daher kam das Problem, da bei der Überprüfung von der if-Schleife Anführungszeichen verwendet wurde.


## Reproduktion des Fehlers:

Öffnen des Programms,

Auswahl der Eingabezeile,

Eingabe einer "2" bei der Frage "Zustand aendern?",

Der Nutzer wird unendlich weiter gefragt.


## Mögliche Lösungen:

Entfernung der Anführungszeichen,

Änderung des Datentyp von z_aendern.

