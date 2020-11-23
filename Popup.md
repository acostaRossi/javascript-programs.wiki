### Alert Box

Viene visualizzata una finestra di avviso, l'utente dovrà fare clic su "OK" per procedere.

`window.alert("sometext");`

Esempio

`alert("I am an alert box!");`

### Confirm Box

Viene visualizzata una finestra di conferma, l'utente dovrà fare clic su "OK" o "Annulla" per procedere.

Se l'utente fa clic su "OK", la casella restituisce true

Se l'utente fa clic su "Annulla", la casella restituisce false.

`window.confirm("sometext");`

Esempio

`if (confirm("Press a button!")) {`

  `txt = "You pressed OK!";`

`} else {`

  `txt = "You pressed Cancel!";`

`}`

### Prompt Box

Viene visualizzata una finestra di messaggio, l'utente dovrà fare clic su "OK" o "Annulla" per procedere dopo aver immesso un valore di input.

Se l'utente fa clic su "OK", la casella restituisce il valore di input. Se l'utente fa clic su "Annulla", la casella restituisce null.

`window.prompt("sometext","defaultText");`

Esempio

`var person = prompt("Please enter your name", "Harry Potter");`

`if (person == null || person == "") {`

  `txt = "User cancelled the prompt.";`

`} else {`

  `txt = "Hello " + person + "! How are you today?";`

`}`

