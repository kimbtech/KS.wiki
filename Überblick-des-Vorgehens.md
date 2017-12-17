# Interpreter
## Schritte

1. Lexing
    - Vorverarbeitung
        - Whitespaces anpassen
        - Tabs zu Blöcken
        - Zeilenenden mit ; versehen
        - include Dateien einfügen
    - Lexing
        - Ziel: ein String ohne Zeilenumbrüche
        - Abstand immer ein Leerzeichen
        - jede Anweisung mit ; beendet
    - [[Codierung des Lexers]]
2. Parsing
    - String des Lexers mittels Grammatik prüfen
    - Array mit einem Element für jede Zeile/ Anweisung
        - Blockende einzelnes }, Anfang TYP{
    - Semantische Anpassungen
        - Alle Schleifen zu while()
            - do While: Inhalt einmal davor kopieren
            - for: Init davor, Bedingung lassen, Inkrement an Ende des Rumpfes 
        - Implikationen umformen 
        - Funktionen definitionen einheitlich, Schreibweise fun name = function() {}
        - Zuweisungen erkennen und zu :=
    - evalusierbares JSON erstellen
3. Evaluation
    - Initialisierung
        - Erzeugen eines Speichers [[RAM JSON]]
            - Bsp: { inner : { name : [ type, val ], ... }, outer : { inner : ... , outer : ... } }
            - Scope des aktuellen Blockes und des darüberliegenden, Variablen aus dem darüberliegenden Block
              sind somit im inneren Ereichbar.
        - Programmcounter definieren (zeigt aktuelle Stelle in [[KS JSON]])
        - [[Stack & Return JSON]] für Positionen der Funktionsaufrufe und Rückgabewerte
          (Speicherinhalte der Blöcke werden über [RAM JSON]] Speicher realisiert)
    - [[Evaluator Events]] (Informationen über den Prozess erhalten und ⏯⏹)
    - Bereitstellen der [[Evaluator Umgebungsvariablen]]
    - Evaluierung des Programms in [[KS JSON]]


>
> Bei allen Schritten muss eine Möglichkeit existieren die gerade betrachtete Stelle im Programm zu finden.
> Sonst keine vernünftigen Fehler möglich.
>