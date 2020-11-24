Un evento HTML rappresenta qualcosa che accade nel browser o che fa l’utente.

Alcuni esempi sono:
* la fine del caricamento di una pagina web nel browser
* la modifica del contenuto di un campo HTML di input (ad es., di una casella di testo, un menu di scelta ecc.)
* il click di un bottone (onclick)
* il passaggio del mouse sopra uno specifico elemento HTML, ecc.

Quando in una pagina web accade un evento, si potrebbe volere fare qualcosa nel browser, nel senso che si vorrebbe vengano eseguite delle istruzioni che facciano una determinata cosa.

Questo è reso possibile da Javascript.

Con l’accoppiata HTML-Javascript, è possibile associare l’esecuzione di istruzioni Javascript al verificarsi di un evento HTML, cioè sfruttare quello che viene detto il meccanismo della programmazione ad eventi.

L’HTML, infatti, permette di aggiungere agli elementi di una pagina HTML i gestori di evento, a cui è possibile assegnare l’esecuzione di istruzioni Javascript.

```javascript
<button onclick="document.getElementById('console').innerHTML = 'Saluti da Javascript'">Saluta</button>

<p id="console"></p>
```

