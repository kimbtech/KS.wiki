# KIMB-Skript

## Über die Sprache

- [[Syntaxdefinition]]
- [[Syntaxbeispiele]]

## Interpreter

1. Lexing
    - Vorverarbeitung
        - Whitespaces anpassen
        - Tabs zu Blöcken
        - Zeilenenden mit ; versehen
        - Implikationen umformen
        - include Dateien einfügen
    - Lexing
        - Ziel: ein String ohne Zeilenumbrüche
        - Abstand immer ein Leerzeichen
        - jede Anweisung mit ; beendet
2. Parsing
    - String des Lexers mittels Grammatik prüfen
    - Array mit einem Element für jede Zeile/ Anweisung
        - Blockende einzelnes }, Anfang TYP{
    - Semantische Anpassungen
        - Alle Schleifen zu while()
            - do While: Inhalt einmal davor kopieren
            - for: Init davor, Bedingung lassen, Inkrement an Ende des Rumpfes 
        - Implikationen umformen 
        - Zuweisungen erkennen und zu :=
    - evalusierbares JSON erstellen
3. Evaluation
    - Erzeugen eines Speicherns (JSON)
        - Bsp: { inner : { name : [ type, val ], ... }, outer : { inner : ... , outer : ... } }
        - Scope des aktuellen Blockes und des darüberliegenden, Variablen aus dem darüberliegenden Block
          sind somit im inneren Ereichbar.
    - Programmcounter definieren (zeigt aktuelle Stelle in KS JSON)
    - Stack für Funktionsaufrufe (Speicherinhalte werden über JSON Speicher realisiert)
    - Rückgabewert Speicher

>
> Bei allen Schritten muss eine Möglichkeit existieren die gerade betrachtete Stelle im Programm zu finden.
> Sonst keine vernünftigen Fehler möglich.
>

### Hinweise
- [[KS JSON Format]] für Evaluator
- [[Evaluator Umgebungsvariablen]]

## Weboberfläche
