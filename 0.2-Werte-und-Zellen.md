###**1.0 Variablen und Werte**

In NÝ++ gibt es wie in Galdur, TPL und Ny Zellen. In NÝ++ gibt es 30 Zellen die genutzt werden können. Sie tragen keine unterschiedliche Namen, sondern werden mit `cell #[nummer];` angewählt. Wenn Beispielsweise die Zelle #3 ausgewählt (`cell #3;`) wird, dann gelten die nächsten Befehle nur für diese Zelle.

> Tipp: In NÝ++ beginnen Zellen immer mit einem #. Beispiel. #1 oder #13

Sobald eine andere Zelle angewählt wurde, zum Beispiel Zelle 7 (`cell #7;`), dann gelten die Befehle danach zur Zelle 7.

Um nun zum Beispiel den Wert von Zelle #1 auf 301 zu setzen, benutzen wir entweder das Schlüsselwort `add` oder `mov`.

`ADD` und `MOV` erklärt:

* ADD
	> Add erhöht den Wert, bzw. fügt einen Wert hinzu.

* MOV
	> Mov löscht die Zelle zuerst und setzt dann ihren Wert.

* REM
  > Wurde noch nicht angesprochen, zieht einen Wert ab.

Beides kann früher oder später, wenn man es nicht begriffen hat, zu Fehlern führen. Ein Beispiel dafür:
Wie wollen jetzt eine Zelle zwei mal verändern, zuerst tue ich das mit ADD, dan mit MOV.

* MOV

So sieht es bei MOV aus:

    cell    #0;
    mov  1;
    mov  2;

Der Wert von der Zelle #0, wird zuerst auf 1 und dann auf 2 gesetzt. Das bedeutet am ende haben wir die 2 in #0 stehen.

* ADD

So siet es bei ADD aus:

    cell #0;
    add 1;
    add 2;


Dem Wert von #0 wird erst 1 hinzugefügt und dann 2. Das bedeutet wir haben zum Schluss eine 3 drin stehen, da `1+2=3`.

Bei ADD und MOV ist es auch möglich, Zellen in Zellen zu verschieben oder zu addieren. Dies geht dann so:

    cell #0;
    add 3;
    cell #1;
    add 1;
    add #0;

Am Ende steht eine 4 in Zelle 1, da zuerst zu Zelle #0 3, dann zu Zelle #1, 1 hinzugefügt wurde und dann der Wert von Zelle #0 in Zelle #1 addiert wird.

Bei MOV dann so:

    cell #2;
    mov 1;
    cell #3;
    mov #2;
Am Ende steht dann die 1 in #3, da sie dorthin verschoben wird. Natürlich behält auch #2 ihren Wert.

* REM

Die Zelle wird gelöscht:

    cell #3;
    add 2;
    rem 2;    

Zur Zelle #3 wird am Anfang 2 dazugezählt und dann wieder 2 abgezogen. Dies geht natürlich auch mit Zellen.

**Zellen auf 0 setzen**

Das geht mit der Funktion `del [zelle];`, diese Funktion löscht den Wert von einer Zelle komplett:

    cell #3;
    add 3;
    del #3;

Am Anfang werden 3 hinzugezählt und dann wird der Wert auf 0 gesetzt. So einfach ist das.