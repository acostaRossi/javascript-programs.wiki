I cicli offrono un modo semplice e rapido per fare cose ripetutamente.

In Javascript i cicli si possono eseguire con:
* ciclo for
* ciclo do ... while
* ciclo while

## Ciclo for
```javascript
for ([espressioneIniziale]; [condizione]; [incremento]) {
  istruzione 1;
  istruzione 2;
  ...
}
```

```javascript
// esempio con incremento di 1 ad ogni iterazione
for(var i=0; i<5; i++) {
  console.log(i);
  alert(i);
}
```

```javascript
// esempio con incremento di 2 ad ogni iterazione
for(var i=0; i<5; i=i+2) {
  console.log(i);
  alert(i);
}
```

## Ciclo do ... while
```javascript
do {
  istruzione1;
  istruzione2;
}
while (condizione);
```

```javascript
var i = 0;
do {
  i += 1;
  console.log(i);
} while (i < 5);
```

## Ciclo while

```javascript
while (condizione) {
  istruzione1;
  istruzione2;
}
```

```javascript
var n = 0;
while (n < 3) {
  n++;
}
```
