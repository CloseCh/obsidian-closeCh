Función expresión:
```js
console.log(square(12)); 
// → ERROR
const square = function(x) { 
	return x * x; 
}; 
console.log(square(12)); 
// → 144
```

Función declarativa:
```js
console.log(square(12)); 
// → 144
function square (x) { 
	return x * x; 
};
console.log(square(12)); 
// → 144
```

Función flecha:
```js
console.log(square(12)); 
// → ERROR
const square = (x) => { 
	return x * x; 
}; 
console.log(square(12)); 
// → 144

const exponente1 = (x) => x * x; 

// Cuando solo tienes un paramatro y un unico valor de retorno
const exponente2 = x => x * x; 

//
const cuerno = () => { 
	console.log("Toot"); 
};
```