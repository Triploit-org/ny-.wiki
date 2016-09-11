###**1.5 If-Abfragen**

Es ist bei den meisten Programmiersprachen so, das man Werte vergleichen kann. So auch hier.
Wenn wir in NÝ++ zwei Werte vergleichen wollen, gibt es dafür 4 Schlüsselwörter:

####**EQ**

EQ überprüft ob eine Zelle einem Wert gleicht. Wenn das so ist, springt es zu einer Sprungmarke:

    eq	#0,1,anfang;

Hier wird überprüft, ob #0 den Wert 1 beinhaltet, wenn dies so ist, dann geht er zur Sprungmarke `anfang`.

####**NEQ**

EQ überprüft ob eine Zelle einem Wert **nicht** gleicht. Wenn das so ist, springt es zu einer Sprungmarke:

    neq	#0,1,anfang;

Hier wird überprüft, ob #0 den Wert 1 beinhaltet, wenn dies so ist, dann geht er zur Sprungmarke `anfang`.
####**LEQ**

LEQ überprüft ob ein Wert kleiner ist als ein Anderer. Wenn das so ist, springt es zu einer Sprungmarke:

    leq	#0,1,anfang;

Hier wird überprüft, ob #0 den Wert 1 beinhaltet, wenn dies so ist, dann geht er zur Sprungmarke `anfang`.
####**GEQ**

LEQ überprüft ob ein Wert größer ist als ein Anderer. Wenn das so ist, springt es zu einer Sprungmarke:

    geq	#0,1,anfang;

Hier wird überprüft, ob #0 den Wert 1 beinhaltet, wenn dies so ist, dann geht er zur Sprungmarke `anfang`.

> Tipp: Natürlich ist es auch möglich, Zellen zu vergleichen: `eq #1,#2,richtig;`
