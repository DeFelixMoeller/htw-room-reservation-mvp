# Anforderungen

> siehe ISO 25010

## Kompatibilität

### Koexistenz

Der MVP soll für die Ausführung auf einem eigenen System ausgelegt werden. Anforderungen für spätere Implementierungen
sind zu einem späteren Zeitpunkt zu prüfen.

---

### Interoperabilität

Das System muss mit dem existierenden LSF und Raummanagement des LFS der Hochschule sowie dem vorhandenen
Benutzermanagement der Hochschule interagieren und Daten austauschen.
Über das Nutzermanagement wird die Verwaltung und Validierung der Nutzer abgeglichen (Auth). Raumdaten, Buchungen etc.
müssen aus dem LSF synchronisiert werden (Read).

Die Nutzerverifizierung erfolgt entsprechend zum Zeitpunkt der Anmeldung der Nutzer.

Die Synchronisation der LSF Daten / Belegungspläne muss mindestens täglich, ansonsten bevorzugt bei Änderungen erfolgen.

---

## Interaktionsfähigkeit

### Schutz vor Fehlbedienung

**Impulsfrage:**
Was ist der schlimmste „Versehentlich-auf-den-roten-Knopf-gedrückt“-Moment, der einem gestressten Nutzer passieren kann?

**Antwort:**
Das Schlimmste ist eine versehentliche Reservierung zu machen oder eine bestehende Reservierung zu stornieren.

**Anforderung:**
Anforderung: Reservierungen und Vorreservierungen müssen jederzeit Stornierbar oder Änderbar sein und durch einen
"Rückgängig machen" Knopf mit Zeitfenster gesichert sein.

### Erkennbarkeit der Angemessenheit (Appropriateness Recognizability)

**Impulsfrage:**
Stellen Sie sich vor, ein neuer Nutzer öffnet die Software zum ersten Mal ohne jegliche Erklärung: Welchen
„Aha-Moment“ muss er in den ersten 10 Sekunden erleben?

**Antwort:**
Er sieht eine interaktive Karte, wo er die Campi & einzelne Gebäude auswählen kann, bzw. bei der Auswahl von
Räumen sieht, wo der Raum liegt


---

