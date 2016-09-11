###**1.4 Eingabe**

Manchmal ist es vonnöten, das der User etwas eingibt. Vorab gesagt:

> Da man nur mit Zahlen arbeiten kann, kann man auch nur Zahlen
> eingeben.

Um nun aber dem User nach Input zu fragen, benutzen wir das Schlüsselwort `inp [zelle];`.
Hier ein Beispiel:

    [wnd]
    [main]
    say "Gib eine Zahl ein: ";
    inp #0;
    prv #0;
    [end]
Bei diesem Programm wird der Benutzer aufgefordert eine Zahl einzugeben und dann Enter zu drücken. Dies kann sehr hilfreich sein um den Benutzer entscheiden zu lassen was passiert.