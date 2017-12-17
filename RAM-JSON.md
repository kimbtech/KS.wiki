# Interpreter
## Aktueller Zustand der Variablen mittels `RAM JSON`

Es sind die Variablen immer im aktuellen Scope definiert und mit Werten belegt.
Beim Zugriff wird zuerst der aktuelle Block `inner` geprüft, falls nicht gefunde
in darüberliegenden Block `outer` (ist wieder ein Block mit `inner` und `outer`; im letzten `outer = null`).

    {
        inner : {
            name1 : [ type, value ],
            name2 : [ type, value ],
            ...
        },
        outer : {
            inner : ...,
            outer : {
                inner : ...,
                outer : null
            }
        }
    }
