# Leistungseffizienz

## Zeitverhalten (Time Behaviour)
Impulsfrage: An welchen Stellen im System wird der Nutzer ungeduldig, wenn er länger als zwei Sekunden warten muss – und wo ist es völlig okay, wenn ein Ergebnis erst am nächsten Morgen per Mail kommt?

Antwort, Anforderung:

 - Wenn das System zu lange braucht um die Bestätigung zu schicken, das soll nicht passieren.
 - Änderungen sowie Belegungen sollen unmittelbar sichtbar sein

## Ressourcenauslastung (Resource Utilization)

Impulsfrage: Unter welchen widrigen Umständen wird die Software genutzt (z. B. schlechtes Mobilfunknetz im Keller, alte Dienst-Laptops, begrenztes Cloud-Budget)?

Antwort, Anforderung:

 - Die Webseite soll auch auf älteren Endgeräten mit begrenzter Rechenleistung flüssig bedienbar sein.
 - Die Anwendung soll möglichst geringe Datenmengen übertragen, um auch bei langsamen Internetverbindungen eine zuverlässige Nutzung zu gewährleisten. --> geringer Datenverbrauch

# Zuverlässigkeit (Reliability)

## Verfügbarkeit (Availability)

Impulsfrage: Was kostet es Ihr Unternehmen (in Euro oder Nerven), wenn das System am Montagmorgen für zwei Stunden komplett stillsteht?

Antwort, Anforderung:

 - Das System sollte rund um die Uhr verfügbar sein.
 - Wartungsarbeiten sollten an nicht üblichen Arbeitszeiten, außerhalb der üblichen Hochschulbetriebszeiten, stattfinden z.B. wochenends oder vor 8 Uhr in der Woche

## Fehlerfreiheit (Faultlessness)

Impulsfrage: Wie viel „Kinderkrankheiten“ verzeihen Ihre Nutzer zum Start (z. B. bei einer Beta-Phase), und wo wird ein Absturz sofort zum Vertrauensverlust?

Antwort, Anforderung:

 - Reservierungsdaten müssen vollständig und korrekt gespeichert werden.
 - Das System darf bei regulärer Nutzung keine widersprüchlichen Raumbelegungen erzeugen.
 - Das System darf nicht vorhandene Reservierungen überschreiben.

# Flexibilität (Flexibility)

## Anpassbarkeit (Adaptability)

Impulsfrage: Wie wahrscheinlich ist es, dass wir in zwei Jahren den Cloud-Anbieter wechseln, eine mobile App nachschieben oder neue Endgeräte anbinden müssen?

Antwort, Anforderung:

 - Die Webseite muss auf unterschiedlichen Bildschirmgrößen, Endgeräten und Betriebssystemen nutzbar sein.
 - Das System soll bei Bedarf um weitere Hochschulstandorte oder Gebäude erweitert werden können.
 - Zusätzliche Raumkriterien, beispielsweise Raumgröße, technische Ausstattung oder Raumtyp, sollen nachträglich ergänzt werden können.

## Installierbarkeit (Installability)

Impulsfrage: Wie gelangen neue Funktionen zum Nutzer: Passiert das unbemerkt über Nacht im Browser oder müssen IT-Administratoren Updates auf tausenden Rechnern verteilen?

Antwort, Anforderung:

 - Die Raumreservierungsseite soll als webbasierte Anwendung ohne lokale Installation auf den Endgeräten nutzbar sein.
 - Softwareupdates sollen zentral bereitgestellt werden, sodass Nutzer keine manuellen Aktualisierungen durchführen müssen.
