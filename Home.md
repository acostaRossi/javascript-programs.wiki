# Qual'è la differenza tra l'oggetto **Window **e l'oggetto **Document **?

Quando JavaScript viene eseguito all'interno del browser, l'oggetto Window è l'oggetto globale JavaScript.
L'oggetto Document è una proprietà dell'oggetto Window.

L'oggetto Window rappresenta la finestra del browser.
L'oggetto Document rappresenta il documento HTML caricato in quella finestra.

L'oggetto Window ha molte proprietà utili come location e la funzione setTimeout.

Poiché l'oggetto Window è l'oggetto globale, non è necessario specificarlo esplicitamente quando si accede alle sue proprietà.
Invece di scrivere Window.setTimeout, puoi semplicemente scrivere setTimeout.
Lo stesso vale per Document, invece di Window.document, puoi semplicemente scrivere document.

