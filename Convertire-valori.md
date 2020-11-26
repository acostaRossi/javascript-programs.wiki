E' utile in molti casi convertire valori da un tipo di dato ad un altro.

Come sappiamo i tipi di dato fondamentali sono:
* string
* number
* boolean

Per convertire un valore 
da boolean a number 

```javascript
Number(true);
```

```javascript
Number(false);
```

oppure da string a number si utilizza:

```javascript
Number("1");
```

Se pero' vogliamo convertire in numero intero possiamo utilizzare:

```javascript
parseInt("1");
```

Viceversa possiamo convertire da number a string in questo modo:

```javascript
var num = 15;
var n = num.toString();
```

oppure semplicemente con

```javascript
var num = 15;
var n = "" + num;
```

Per convertire da boolean a string:

```javascript
var bool = true;
var x = bool.toString();
```

