Come includere uno script in una pagina HTML.

Ci sono 2 modi:
* script direttamente nella pagina
* script in un file esterno

### script direttamente nella pagina

```javascript
<script type='text/javascript'>
  var hello = "Hello world";
</script>
```

si potrebbe utilizzare anche la sintassi seguente che pero' e' obsoleta.
```javascript
<script language='javascript'>
  var hello = "Hello world";
</script>
```

![](https://github.com/acostaRossi/javascript-programs/blob/main/guida/images/8.PNG)

### script in un file esterno

Creare un file .js e poi richiamare il file stesso in questo modo:

```javascript
<script type='text/javascript' language='javascript' src='pathFile/nomefile.js'></script>
```

nomefile.js
```javascript
var hello = "Hello world";
```

