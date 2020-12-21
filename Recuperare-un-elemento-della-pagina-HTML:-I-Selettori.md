[Esempio](https://github.com/acostaRossi/javascript-programs/blob/main/selettori.html)

I selettori in Javascript sono delle funzioni che permettono di recuperare uno o più elementi dal DOM.

I più famosi sono:

### document.getElementById()

Permette di recuperare un elemento sfruttando la proprietà id assegnata al tag stesso.

```javascript
<p id="testo">Hello World</p>

var element = document.getElementById("testo");
```

### document.getElementsByClassName();

Permette di recuperare un elemento sfruttando la proprietà class assegnata al tag stesso.

```javascript
<p class="paragrafo">Hello World</p>

var elements = document.getElementsByClass("paragrafo");
```

### document.getElementsByTagName();

Permette di recuperare un elemento sfruttando il tipo di tag dell'elemento.

```javascript
<p>Hello World</p>

var elements = document.getElementsByTagName("p");
```
