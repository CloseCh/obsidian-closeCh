#JavaScript 

## Enlace global

```js 
var global = "test";
```

```js
if (...) {
	var global = "test"; // sigue siendo global, el scope no es local
}
console.log(global);
// -> test
```

## Enlace local

```js
let local = "test";
```

```js
if (...) {
	let local = "test";// El scope solo dentro del if
}
console.log(local);
// -> ERROR
```

## Constantes

No son reasignarles, una única declaración.

```js
const local = "test";
local = "re"; 
// -> ERROR
```

