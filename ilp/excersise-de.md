# Individuelle Learning Phase: Anmeldeformular mit React 19 und manueller Validierung

## Dein Ziel

Du baust ein praxisnahes Anmeldeformular für einen Workshop in React 19.  
Dabei arbeitest du zuerst mit einem unkontrollierten Formular, wandelst es anschließend in ein kontrolliertes Formular um und ergänzt danach eine manuelle Validierung mit passenden Fehlermeldungen und sinnvollem Verhalten bei ungültigen Eingaben.

## Das brauchst du

- eine laufende React-19-Umgebung, z. B. mit Vite
- einen Editor
- einen Browser mit DevTools
- Grundkenntnisse zu Komponenten, Events und `useState`

## Zeitplanung

- 10 Minuten: Projekt vorbereiten und Oberfläche anlegen
- 20 Minuten: Uncontrolled Formular umsetzen
- 25 Minuten: Controlled Formular mit `useState` umsetzen
- 25 Minuten: Formular absenden und Daten verarbeiten
- 25 Minuten: Manuelle Validierung und Fehlermeldungen ergänzen
- 15 Minuten: Ungültige Zustände verbessern, testen und aufräumen

## Basis-Aufgaben

### Aufgabe 1:

Formular-Grundgerüst aufbauen **Ziel:** Du erstellst eine realistische Formularoberfläche als Ausgangspunkt für alle weiteren Aufgaben.

**Arbeitsauftrag:**  
Lege eine Komponente `WorkshopRegistration` an und binde sie in deine App ein.  
Erstelle ein Formular mit mindestens diesen Feldern:

- Vorname
- Nachname
- E-Mail
- Teilnehmerzahl
- Teilnahmeart als Select, z. B. `vor Ort` oder `online`
- Nachricht als Textarea
- Checkbox für Datenschutz-Zustimmung

Ergänze außerdem:

- eine Formularüberschrift
- einen Absende-Button
- einen Bereich unter dem Formular für Rückmeldungen oder Ausgaben

Achte auf saubere Beschriftungen mit `label` und sinnvolle `name`-Attribute.

**Erwartetes Ergebnis / Soll-Zustand:**  
Du siehst ein vollständig aufgebautes Formular mit allen Feldern und einem klaren Layout. Es gibt noch keine oder nur minimale Logik.

### Aufgabe 2:

Uncontrolled Formular testen **Ziel:** Du arbeitest praktisch mit einem unkontrollierten Formular und liest die Werte erst beim Absenden aus.

**Arbeitsauftrag:**  
Setze das Formular zunächst als unkontrolliertes Formular um.  
Verwende keine zentrale `useState`-Verwaltung für alle Eingaben. Lies die Werte erst im Submit-Handler aus, z. B. über das Formular-Element und `FormData`.

Beim Absenden soll Folgendes passieren:

- Die Standardaktion des Formulars wird verhindert.
- Alle aktuellen Feldwerte werden ausgelesen.
- Die Werte werden in der Konsole ausgegeben.
- Unter dem Formular wird eine kompakte Zusammenfassung angezeigt.

Teste dabei mindestens diese Fälle:

- leere Felder
- ausgefüllte Felder
- Checkbox aktiviert und nicht aktiviert

**Erwartetes Ergebnis / Soll-Zustand:**  
Du kannst das Formular absenden und erhältst die eingegebenen Werte, ohne dass du jeden Input mit `useState` steuerst.

### Aufgabe 3:

Formular auf Controlled Inputs umstellen **Ziel:** Du verwaltest alle Formularwerte zentral mit React-State.

**Arbeitsauftrag:**  
Baue das Formular in ein kontrolliertes Formular um.  
Lege dafür einen State für die Formulardaten an, z. B. als Objekt mit allen Feldern. Verbinde alle Inputs mit `value` bzw. `checked` und aktualisiere die Werte über `onChange`.

Achte darauf, dass du:

- Textfelder korrekt mit `value` bindest
- das Select korrekt steuerst
- die Textarea kontrolliert verwendest
- die Checkbox über `checked` steuerst
- möglichst einen gemeinsamen Change-Handler für mehrere Felder verwendest

Zeige die aktuellen Formulardaten zusätzlich unterhalb des Formulars als Live-Vorschau an.

**Erwartetes Ergebnis / Soll-Zustand:**  
Alle Eingaben werden durch React-State gesteuert. Änderungen im Formular erscheinen sofort in der Live-Vorschau.

### Aufgabe 4:

Formulardaten verarbeiten und absenden **Ziel:** Du verarbeitest die Werte beim Absenden gezielt weiter.

**Arbeitsauftrag:**  
Ergänze einen Submit-Handler für das kontrollierte Formular.  
Beim Absenden sollst du:

- die Standardaktion verhindern
- die Formulardaten in ein gut lesbares Objekt überführen
- eine Zusammenfassung für den Benutzer anzeigen
- einen erfolgreichen Absendezustand im UI kenntlich machen

Baue die Ausgabe so, dass sie realistisch wirkt, zum Beispiel:

- „Danke, Max Mustermann. Deine Anmeldung für 2 Personen wurde gespeichert.“
- zusätzlich eine Liste mit den übermittelten Daten

Optional kannst du ein `submittedData`-State anlegen, damit du zwischen aktuellen Eingaben und zuletzt abgesendeten Daten unterscheiden kannst.

**Erwartetes Ergebnis / Soll-Zustand:**  
Nach dem Absenden erscheint eine verständliche Bestätigung mit den zuletzt übermittelten Werten.

### Aufgabe 5:

Manuelle Validierung und ungültige Zustände umsetzen **Ziel:** Du prüfst Eingaben selbst, zeigst Fehlermeldungen an und behandelst ungültige Formularzustände sinnvoll.

**Arbeitsauftrag:**  
Ergänze eine manuelle Validierung für das Formular. Setze mindestens diese Regeln um:

- Vorname ist Pflicht
- Nachname ist Pflicht
- E-Mail ist Pflicht und muss ein gültiges Format haben
- Teilnehmerzahl muss mindestens `1` sein
- Nachricht muss mindestens `10` Zeichen lang sein
- Datenschutz-Zustimmung muss aktiviert sein

Lege einen State für Fehler an und zeige Fehlermeldungen direkt am jeweiligen Feld an.  
Sorge dafür, dass das Formular bei ungültigen Daten nicht als erfolgreich abgesendet wird.

Ergänze außerdem ein sinnvolles Verhalten für ungültige Zustände:

- Absende-Button deaktivieren, wenn zentrale Bedingungen nicht erfüllt sind  
  oder
- Validierung erst beim Absenden und danach bei Änderungen erneut prüfen

Teste gezielt mehrere fehlerhafte Kombinationen.

**Erwartetes Ergebnis / Soll-Zustand:**  
Ungültige Eingaben werden erkannt, passende Fehlermeldungen werden angezeigt, und ein erfolgreiches Absenden ist nur bei gültigen Daten möglich.

## Erweiterungsaufgaben

### Erweiterungsaufgabe 1: Validierungslogik auslagern

**Ziel:** Du strukturierst deine Formularlogik sauberer und trennst Validierung von der UI.

**Arbeitsauftrag:**  
Lagere die Validierungsregeln in eine eigene Funktion aus, z. B. `validateForm(formData)`.  
Die Funktion soll ein Fehlerobjekt zurückgeben, das du im Formular weiterverwendest.

Prüfe, ob dein Submit-Handler und dein Change-Handler dadurch übersichtlicher werden.

**Erwartetes Ergebnis / Soll-Zustand:**  
Deine Komponente ist besser lesbar, und die Validierung ist an einer zentralen Stelle definiert.

### Erweiterungsaufgabe 2: Felder erst nach Interaktion als fehlerhaft markieren

**Ziel:** Du verbesserst die Benutzerführung im Formular.

**Arbeitsauftrag:**  
Ergänze einen `touched`-State oder eine vergleichbare Lösung.  
Zeige Fehlermeldungen erst dann an, wenn du ein Feld bereits fokussiert und wieder verlassen oder verändert hast.

Achte darauf, dass beim ersten Laden nicht sofort überall Fehler sichtbar sind.

**Erwartetes Ergebnis / Soll-Zustand:**  
Fehlermeldungen erscheinen gezielter und wirken benutzerfreundlicher.

### Erweiterungsaufgabe 3: Formular nach erfolgreichem Absenden zurücksetzen

**Ziel:** Du ergänzt einen vollständigen Abschluss des Formularprozesses.

**Arbeitsauftrag:**  
Setze nach erfolgreichem Absenden alle Felder auf sinnvolle Startwerte zurück.  
Sorge dafür, dass auch Fehlerzustände, Erfolgsmeldung und Live-Vorschau konsistent behandelt werden.

Prüfe danach erneut den gesamten Ablauf:

- Formular ausfüllen
- erfolgreich absenden
- Formular zurückgesetzt sehen
- erneut ausfüllen können

**Erwartetes Ergebnis / Soll-Zustand:**  
Nach einem erfolgreichen Submit startet das Formular sauber neu, ohne alte Fehler oder widersprüchliche Zustände.

## Wichtige Hinweise

- Arbeite schrittweise und teste nach jeder Aufgabe.
- Baue erst die Grundfunktion und ergänze danach Validierung und Feinschliff.
- Achte besonders auf den Unterschied zwischen `value` und `checked`.
- Prüfe auch Randfälle, z. B. leere Eingaben, Leerzeichen, ungültige E-Mail-Adressen und nicht aktivierte Checkboxen.
- Halte deine State-Struktur so einfach wie möglich.
- Benenne States, Handler und Felder konsistent.

## Reflexionsfragen

- Woran hast du im Code den Unterschied zwischen Controlled und Uncontrolled Inputs am deutlichsten erkannt?
- Welche Vorteile hattest du beim kontrollierten Formular gegenüber der unkontrollierten Variante?
- An welcher Stelle war die Validierungslogik am fehleranfälligsten?
- Wie hast du verhindert, dass ungültige Daten als erfolgreich abgesendet werden?
- Welche Teile deiner Lösung würdest du bei einem größeren Formular als Nächstes vereinfachen oder auslagern?

---