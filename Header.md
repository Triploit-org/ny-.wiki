###**1.0.1 Header**

Header stehen immer in eckigen Klammern und beschreiben einen einzigen Befehl der dem Parser sagt wie er den Code behandeln soll:

> Tipp: Kommentare beginnen und enden mit einem ?, sie werden vom Interpreter ignoriert.

    [end] ? Beendet ein Programm ?
    [wnd] ? Es kommt keine RETURN Nachricht beim beenden ohne [end] ?
    [main] ? Legt die Main-Date fest, ist aber eher unwichtig ?

Diese Header (außer [end]), sollten immer am Anfang einer Datei stehen:

    [wnd] ? Retrun wird nicht angezeigt ?
    [main] ? Dies hier ist die Main-Datei ?
    cell #0;
    add 5;
    cell #1;
    add #0;
    add 4;
    [end] ? Programm wird hier unwiederruflich beendet ?
