# Vordefinierte Funktionen

Es gibt eine vordefinierte Funktion `doJS( str a  )` welche es erlaubt JavaScript Code (genau eine anonyme
Funktion, also sowas wie

    function(){ console.log( 1 ); }

auszuführen und von dort auf die Umgebung zuzugreifen. (Ausgaben, Eingaben, ...)

Sofern die übergebenen JS-Funktion im String ein `return` hat, dann ist die Ausführung synchron, das heißt der
Evaluator wartet bis zur Rückgabe.

Der Rückgabewert der JS-Funktion ist der Rückgabewert des `doJS`-Aufrufs.

Wenn die JS-Funktion kein `return` hat, dann ist sie asynchron, das heißt der Evaluator arbeitet direkt weiter.
Sollte der String der JS-Funktion mit `sync`, also z.B. `sync functi ...` beginnen, dann wartet der Evaluator auf einen Aufruf seiner JS-Funktion `evalOn();` bevor er weiter arbeitet.

Mittels `evalError();` lässt sich eine Fehlermeldung (und Abbruch des Programms) im JS-Code erzeugen.
Als Parameter kann eine Meldung übergeben werden.

# Bibliotheken

Funktion wie `foreach, length, swap` sind für Arrays und Objekte als Bibliotheken vorhandnen, die Funktionen basieren oft auf doJS-Aufrufen.

Auch Outputs und Inputs sind so möglich.

# Speicher

Mittels JavaScript kann man auf den aktuellen Speicher des Interpreters zugreifen und daraus bestimmte Daten ziehen.