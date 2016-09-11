###**1.1 Ausgabe**

Wir haben zwar jetzt schon ein bisschen mit Werten gearbeitet, jedoch konnten wir diese nie Ausgeben. Um jedoch zu Überprüfen ob ein Quellcode hinhaut, müssen wir die Werte manchmal ausgeben. Um Zellen auszugeben benutzen wir das Schlüsselwort `prv [zelle];`.

Beispiel dafür:

    [wnd]
    cell #0;
    add 5;
    prv #0;@
    [end]
Ausgabe:

    user@pc:~$ ./nypp test.ny
    NÝ++ Interpreter - V0.4.8
    Copyright (c) Triploit
    Alle Rechte vorbehalten.

    5
    user@pc:~$ _


PRV gibt also 5 aus, das @ am Ende kann weggelassen werden, jedoch steht es für einen Zeilenumbruch. Man kann auch mehrere @ schreiben um mehr Zeilenumbrüche hervorzurufen.

Um aber ganze Sätze auszugeben, gibt es zwei möglichkeiten. Zum einen kann man den Wert einer Zelle in ASCII Zeichen umwandeln, das geht mit dem Schlüsselwort `pstr [zelle];`.

    [wnd]
    [main]
    cell #0;
    add 2;
    pstr #0;@
    [end]

Lässt ein "B" auf der Konsole erscheinen. Hier wird das Zahlensystem A1-Z26 verwendet.

Aber das ist für große Texte meißt zu umständlich, deshalb gibt aus auch noch das Schlüsselwort `say "Dies ist ein Beispieltext!";`

    [wnd]
    [main]
    say "Hallo Welt!";@
    [end]
In Anführungszeichen wird dann der Satz gegeben, die Ausgabe wäre dann `Hallo Welt`.
