# Anforderungen

> siehe ISO 25010

## Kompatibilität

### Koexistenz


### Interoperabilität

Das System muss mit dem existierenden LSF und Raummanagement des LFS der Hochschule sowie dem vorhandenen Benutzermanagement der Hochschule interagieren und Daten austauschen.
Über das Nutzermanagement wird die Verwaltung und Validierung der Nutzer abgeglichen (Auth). Raumdaten, Buchungen etc. müssen aus dem LSF synchronisiert werden (Read).

## Interaktionsfähigkeit

### Schutz vor Fehlbedienung

Impulsfrage: Was ist der schlimmste „Versehentlich-auf-den-roten-Knopf-gedrückt“-Moment, der einem gestressten Nutzer passieren kann?
Antwort: Das Schlimmste ist eine versehentliche Reservierung zu machen oder eine bestehende Reservierung zu stornieren

Anforderung: Reservierungen und Vorreservierungen müssen zu jeder Zeit Stornierbar oder Änderbar sein und durch einen weiteren "Rückgängig machen" Knopf mit Zeitfenster gesichert sein.

### Erkennbarkeit der Angemessenheit (Appropriateness Recognizability)

Impulsfrage: Stellen Sie sich vor, ein neuer Nutzer öffnet die Software zum ersten Mal ohne jegliche Erklärung: Welchen „Aha-Moment“ muss er in den ersten 10 Sekunden erleben?
Antwort: Er sieht eine interaktive Karte, wo er die Campi & einzelne Gebäude auswählen kann, bzw. bei der Auswahl von Räumen sieht, wo der Raum liegt
