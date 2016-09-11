###**1.2 Rechnen**

Eine Möglichkeit haben wir schon betrachtet, nämlich ADD. In NÝ++ gibt es jedoch ein anderes Schlüsselwort dafür, das alle vier Grundrechenarten rechnen kann. Dieses Schlüsselwort nennt sich `cal`:

    [wnd]
    cell #1;
    mov 4;
    cell #2;
    mov 5;
    cal #1+#2;
    prv #1;@
    [end]
Wir sehen das #1 und #2 zusammengerechnet wurden, danach wird das Ergebnis in #1 gespeichert, was dann ausgegeben wird.

Statt einem Plus, können folgende Zeichen auch eingesetzt werden:  
 `*` (Multiplikation)  
 `/` (Divison)  
 `-` (Subtraktion)
