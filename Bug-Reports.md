## Bug-Report ([Dennis, Reimann])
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

## Bug-Report ([Vorname, Nachname])
[...]

## Bug-Report ([Vorname, Nachname])
[...]

