# 6. Informationssicherheit (Security)

**Anforderung:**

Es dürfen nur die minimal notwendigen Daten für die Funktion der Seite gespeichert werden.

**Relevanz:**

Nutzerdaten können im Falle eines Angriffs auf die Datensysteme nach außen gelangen. Werden Daten nicht gespeichert,
können diese auch nicht abfließen.

**Überprüfbarkeit:**

Abgleich der Prozessdaten (Daten, die für die Funktion des Produkts notwendig sind) mit den gespeicherten Daten.
Die Zahl der über die für den Prozess notwendigen gespeicherten Daten soll gegen 0 gehen.

# 7. Wartbarkeit (Maintainability)

**Anforderung:**

Schnittstellen zu anderen Systemen sind in Art, Protokoll und Parametern zu dokumentieren.

**Relevanz:**

Eine ausführliche Schnittstellendokumentation (manuell oder automatisch) gewährleistet den Überblick über Funktionen die
im Falle von z. B. Updates getestet und ggf. angepasst werden müssen. So wird auch gewährleistet, dass dokumentiert ist,
welche äußeren Funktionen vom System.

**Überprüfbarkeit:**

Ist für jede Schnittstelle im Programmcode eine entsprechende Dokumentation (z. B. OpenAPI inkl. kurzer Beschreibung)
angelegt?
Anteil der Schnittstellen mit Doku an der Gesamtanzahl.

**Anforderung:**

Klare angepasste Fehlermeldungen und custom Exceptions im Code, um die schnelle Fehleranalyse zu gewährleisten.

**Relevanz:**

Das Projekt soll - wo sinnvoll - angepasste Exceptions und eindeutige Fehlermeldungen (ggf. mit eigenen Fehlercodes)
verwenden, um die Rückverfolgbarkeit von Fehlern im Betrieb zu erleichtern und lange Ausfallzeiten zu vermeiden.

**Messbarkeit:**

Durchschnittliche Dauer zur Fehleranalyse, bis der relevante Codebaustein identifiziert wurde.
Enthalten Fehlerstellen (catch-statements) entsprechende Ausgaben an Konsole oder Nutzer?

# 9. Betriebssicherheit

**Anforderung:**

Die Software-Infrastruktur muss für eine zeitgleiche Anfrage durch alle Nutzer der Seite ausgelegt sein und
entsprechende Ressourcen für entweder die Bearbeitung oder Hinweise an die Nutzer bereitstellen.

**Relevanz:**

Bei langen Wartezeiten können zusätzliche Anfragen durch Nutzer entstehen, wenn diese ungeduldig werden. Dies kann ggf.
zu
Ausfällen des Systems führen.

**Überprüfbarkeit:**

Auslastung des Systems bei zeitgleicher Abfrage durch 20 % der potenziellen Gesamtnutzer.
Systemauslastung im Normalbetrieb.

**Anforderung:**

Automatischer Fallback bei Systemausfall. Die Webseite soll eine entsprechende Plain-Seite schalten, falls das System
ausfällt.

**Relevanz:**

Sollte die Seite überlastet sein, könnten Nutzer weitere Anfragen starten oder zusätzliche Tickets gegenüber dem
Kundenservice erzeugen, welches die Arbeitslast bei einem Ausfall aktiv verschlimmern würde.

**Messbarkeit:**
Wenn der Hauptserver abschaltet, wird dann eine entsprechende Fallback-Seite angezeigt?