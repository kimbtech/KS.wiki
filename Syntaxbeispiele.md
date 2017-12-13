# Elementare Operationen

    a + 0
    a + b
    1 + 9
    1 +    9
    1+9

`*, -, /, %` identisch

Also Wert/Variable Verbinder Wert/Variable, Verschachtelung möglich, bzw. auch ein Ausdruck wie eine Funktion

# Elementare Vergleiche

    a = 0, a <= 0, a != a
    a < b, a > ( 1 + 0 )

Es wird immer das vergleichende `=` angewendet, außer es ist das erste Zeichen einer Zeile hinter dem Variablennamen und vor dem Namen steht nichts in der Zeile (ausgenommen TAB).
Keine bitweisen Operatoren!

# Boolsche Operationen

    a | b, a |   b
    ( a&b ) => !c

Aussagenlogische Formeln, und, oder, nicht, implikation
(Klammerung und Bindung nach mathem. Definition; Implikation `a => b` wird intern zu `!a | b`)

# Zuweisung, Deklaration

Variablenname muss vorne in Zeile stehen, danach `=`.
Variablen müssen dekalriert werden!

## Deklaration und Initialisierung

    var a = 0   // ungetypte Variable
    int b = 2   // fest als int getypt
    flo c =  1/7 
    boo d = true
    int e[] = [ 1, 2, 3 ];  // bel. ändrbare Länge, Index beginnend ab 0, int gibt typen innen vor
    obj f[] = { attr1 = 2, attr2 = 5 } // bel. innere Typen, attr. Name String
    str g = "Hier"

Intern wird `=` zu `:=`, man kann auch direkt `:=` nutzen.
Initialisierung kann auch entfallen, dann einfach `var a;`.

### Funktionen sind auch Variablen, zwei Wege der Deklaration:

    fun h = function( int attr1, attr2, boo attr3 = false  ){ return } 
    fun h( int attr1, attr2, boo attr3 = false ){ return }

Attribute können Typen haben, mittels `=` kann ein Vorgabewert gesetzt werden, quasi als Ersatz für Überladung.
Rückgaben werden mit `return` angegeben, ohne `return` ist die Funktion `void`, andernfalls gibt die Variable hinter Return den Typen an.

## Zuweisung

> ToDo

# Ganzes Programm

    fun selectionSort( int A[] ){
        int n = length( A )
        int links = 1
        int tmp;
        do{
            int min = links
            for( i = links + 1; i <= n; i++ ){
                if( A[i] < A[min] ){
                    min = i
                }
            }
            tmp = A[min]
            A[min] = A[links]
            A[links] = tmp
            links++
        } while( links < n )
    }

In der Kurzform:

    fun selectionSort( int A[] )
        int n = length( A )
        int links = 1
        int tmp;
        do
            int min = links
            for( i = links + 1; i <= n; i++ )
                if( A[i] < A[min] )
                    min = i
            tmp = A[min]
            A[min] = A[links]
            A[links] = tmp
            links++
        while( links < n )