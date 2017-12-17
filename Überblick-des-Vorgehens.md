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
    - String des Lexers mittels [[KS Grammatik]] prüfen
    - Array mit einem Element für jede Zeile/ Anweisung
        - Blockende einzelnes }, Anfang TYP{
    - Semantische Anpassungen
        - Alle Schleifen zu while()
            - do While: Inhalt einmal davor kopieren
            - for: Init davor, Bedingung lassen, Inkrement an Ende des Rumpfes 
        - Implikationen umformen 
        - Funktionen definitionen einheitlich, Schreibweise fun name = function() {}
        - Zuweisungen erkennen und zu :=
    - evalusierbares [[KS JSON]] erstellen
3. Evaluation
    - Initialisierung
        - Erzeugen eines Speichers [[RAM JSON]]
        - [[Stack & Return JSON]] für Positionen der Funktionsaufrufe und Rückgabewerte sowie Programmcounter
          auf [[KS JSON]] (Speicherinhalte der Blöcke werden über [RAM JSON]] Speicher realisiert)
    - [[Evaluator Events]] (Informationen über den Prozess erhalten und ⏯⏹)
    - Bereitstellen der [[Evaluator Umgebungsvariablen]]
    - Evaluierung des Programms in [[KS JSON]]


>
> Bei allen Schritten existert eine Möglichkeit die gerade betrachtete Stelle im Ausgangs-Programm zu finden.
> Sonst keine vernünftigen Fehler möglich. [[Interpeter ErrorHandling]]
>