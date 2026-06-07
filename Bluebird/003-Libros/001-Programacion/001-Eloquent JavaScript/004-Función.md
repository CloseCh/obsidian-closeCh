#JavaScript 

Las funciones son una de las herramientas más centrales en la programación en JavaScript. El concepto de envolver un fragmento de programa en un valor tiene muchos usos. Nos proporciona una manera de estructurar programas más grandes, de reducir la repetición, de asociar nombres con subprogramas y de aislar estos subprogramas entre sí. La aplicación más evidente de las funciones es definir nuevos vocabulario. Crear nuevas palabras en prosa suele ser de mal estilo, pero en la programación es indispensable

## Definir una función

### Función expresión

Creación de una función expresión que es la más recomendada hoy en día
```js
const square = function(x) { 
	return x * x; 
}; 
console.log(square(12)); 
// → 144
```

Una función se crea con una expresión que comienza con la palabra clave function. Las funciones tienen un conjunto de parámetros (en este caso, solo x) y un cuerpo, que contiene las declaraciones que se ejecutarán cuando se llame a la función.

### Función declarativa
```js
function square (x) { 
	return x * x; 
}; 
console.log(square(12)); 
// → 144
```

La declaración define el enlace square y lo apunta a la función dada. Es un poco más fácil de escribir y no requiere un punto y coma después de la función

El código anterior funciona, incluso aunque la función esté definida debajo del código que la usa. Las declaraciones de función no forman parte del flujo de control regular de arriba hacia abajo. Conceptualmente se mueven al principio de su alcance y pueden ser utilizadas por todo el código en ese alcance. A veces esto es útil porque ofrece la libertad de ordenar el código de una manera que parezca más clara, sin tener que preocuparse por definir todas las funciones antes de que se utilicen.

### Función flecha

```js
const square = (x) => { 
	return x * x; 
}; 
console.log(square(12)); 
// → 144
```

En lugar de la palabra clave function, utiliza una flecha (=>) compuesta por un signo igual y un caracter mayor que (no confundir con el operador mayor o igual, que se escribe >=):

La flecha viene después de la lista de parámetros y es seguida por el cuerpo de la función. Expresa algo así como “esta entrada (los parámetross) produce este resultado (el cuerpo)”.

Otras formas de declararlo: 

```js
const exponente1 = (x) => { return x * x; }; 
const exponente2 = x => x * x; // Cuando solo tienes un paramatro

const cuerno = () => { 
	console.log("Toot"); 
};
```

## Ligaduras y ámbitos

Cada ligadura tiene un ámbito, que es la parte del programa en la que la ligadura es visible. Para las ligaduras definidas fuera de cualquier función, bloque o módulo , el ámbito es todo el programa—puedes hacer referencia a esas ligaduras donde quieras. Estas se llaman globales.

Las ligaduras declaradas con let y const en realidad son locales al bloque en el que se declaran, por lo que si creas una de esas dentro de un bucle, el código antes y después del bucle no puede “verla”

En JavaScript anterior a 2015, solo las funciones creaban nuevos ámbitos, por lo que las ligaduras de estilo antiguo, creadas con la palabra clave var, son visibles en toda la función en la que aparecen—o en todo el ámbito global, si no están dentro de una función.

```js
let x = 10; // global 
if (true) { 
	let y = 20; // local al bloque 
	var z = 30; // también global 
}
```

Cada ámbito puede “mirar hacia afuera” al ámbito que lo rodea, por lo que x es visible dentro del bloque en el ejemplo. La excepción es cuando múltiples ligaduras tienen el mismo nombre—en ese caso, el código solo puede ver la más interna. Por ejemplo, cuando el código dentro de la función halve hace referencia a n, está viendo su propio n, no el n global.

```js
const halve = function(n) { 
	return n / 2; 
}; 
let n = 10; 
console.log(halve(100)); 
// → 50 
console.log(n); 
// → 10
```

## Ámbito anidado

JavaScript distingue no solo entre ligaduras globales y locales. Bloques y funciones pueden ser creados dentro de otros bloques y funciones, produciendo múltiples grados de localidad.

```js
const hummus = function(factor) { 
	const ingredient = function(amount, unit, name) { 
		let ingredientAmount = amount * factor; 
		if (ingredientAmount > 1) { 
			unit += "s"; 
		} 
		console.log(`${ingredientAmount} ${unit} ${name}`); 
	}; 
	ingredient(1, "lata", "garbanzos"); 
	ingredient(0.25, "taza", "tahini"); 
	ingredient(0.25, "taza", "jugo de limón"); 
	ingredient(1, "diente", "ajo"); 
	ingredient(2, "cucharada", "aceite de oliva"); 
	ingredient(0.5, "cucharadita", "comino"); 
};
```

El código dentro de la función ingredient puede ver el enlace factor desde la función exterior, pero sus enlaces locales, como unit o ingredientAmount, no son visibles en la función exterior. 

El conjunto de enlaces visibles dentro de un bloque está determinado por el lugar de ese bloque en el texto del programa. Cada bloque local también puede ver todos los bloques locales que lo contienen, y todos los bloques pueden ver el bloque global. Este enfoque de visibilidad de enlaces se llama lexicografía.

## Funciones como valores

Un enlace de función generalmente simplemente actúa como un nombre para una parte específica del programa. Este enlace se define una vez y nunca se cambia. Esto hace que sea fácil confundir la función y su nombre. Pero los dos son diferentes. 

Un valor de función puede hacer todas las cosas que pueden hacer otros valores: se puede utilizar en expresiones arbitrarias, no solo llamarlo. Es posible almacenar un valor de función en un nuevo enlace, pasarlo como argumento a una función, etc. De manera similar, un enlace que contiene una función sigue siendo solo un enlace regular y, si no es constante, se le puede asignar un nuevo valor, así:

```js
let launchMissiles = function() { 
	missileSystem.launch("now"); 
}; 
if (safeMode) { 
	launchMissiles = function() {
		/* no hacer nada */
	}; 
}
```

## La pila de llamadas

Dado que una función tiene que regresar al lugar que la llamó cuando termina, la computadora debe recordar el contexto desde el cual se realizó la llamada. En un caso, console.log tiene que regresar a la función saludar cuando haya terminado. En el otro caso, regresa al final del programa.

El lugar donde la computadora almacena este contexto es la pila de llamadas.

Cada vez que se llama a una función, el contexto actual se almacena en la parte superior de esta pila. Cuando una función devuelve, elimina el contexto superior de la pila y usa ese contexto para continuar la ejecución.

Almacenar esta pila requiere espacio en la memoria de la computadora.

Cuando la pila crece demasiado, la computadora fallará con un mensaje como “sin espacio en la pila” o “demasiada recursividad”. El siguiente código ilustra esto al hacerle a la computadora una pregunta realmente difícil que causa un vaivén infinito entre dos funciones. O más bien, sería infinito, si la computadora tuviera una pila infinita. Como no la tiene, nos quedaremos sin espacio o “reventaremos la pila”.

## Argumentos Opcionales

El siguiente código está permitido y se ejecuta sin ningún problema:

```js
function square(x) { return x * x; } 
console.log(square(4, true, "erizo")); 
// → 16
```

Hemos definido square con solo un parámetro. Sin embargo, cuando lo llamamos con tres, el lenguaje no se queja. Ignora los argumentos adicionales y calcula el cuadrado del primero.

JavaScript es extremadamente flexible en cuanto al número de argumentos que puedes pasar a una función. Si pasas demasiados, los extras son ignorados. Si pasas muy pocos, los parámetros faltantes se les asigna el valor undefined.

Si escribes un operador = después de un parámetro, seguido de una expresión, el valor de esa expresión reemplazará al argumento cuando no se le dé. Por ejemplo, esta versión de roundTo hace que su segundo argumento sea opcional. Si no lo proporcionas o pasas el valor undefined, por defecto será uno:+

```js
function roundTo(n, step = 1) { 
	let remainder = n % step; 
	return n - remainder + (remainder < step / 2 ? 0 : step); 
}; 
console.log(roundTo(4.5)); 
// → 5 console.log(roundTo(4.5, 2)); // → 4
```

## Clausura

La capacidad de tratar las funciones como valores, combinada con el hecho de que las vinculaciones locales se recrean cada vez que se llama a una función, plantea una pregunta interesante: 

¿Qué sucede con las vinculaciones locales cuando la llamada a la función que las creó ya no está activa?

El siguiente código muestra un ejemplo de esto. Define una función, wrapValue, que crea un enlace local. Luego devuelve una función que accede y devuelve este enlace local:

```js
function wrapValue(n) { 
	let local = n; 
	return () => local; 
} 
let wrap1 = wrapValue(1); 
let wrap2 = wrapValue(2); 
console.log(wrap1()); 
// → 1 
console.log(wrap2()); 
// → 2
```

Esto está permitido y funciona como esperarías: ambas instancias del enlace aún pueden accederse. Esta situación es una buena demostración de que los enlaces locales se crean nuevamente para cada llamada, y las diferentes llamadas no afectan los enlaces locales de los demás.

Esta característica, poder hacer referencia a una instancia específica de un enlace local en un ámbito superior, se llama clausura.

Este comportamiento no solo te libera de tener que preocuparte por la vida útil de los enlaces, sino que también hace posible usar valores de función de formas creativas.

Con un ligero cambio, podemos convertir el ejemplo anterior en una forma de crear funciones que multiplican por una cantidad arbitraria:

```js
function multiplier(factor) { 
	return number => number * factor; 
} 
let twice = multiplier(2); 
console.log(twice(5)); 
// → 10
```

Pensar en programas de esta manera requiere algo de práctica. Un buen modelo mental es pensar en los valores de función como que contienen tanto el código en su cuerpo como el entorno en el que fueron creados. Cuando se llama, el cuerpo de la función ve el entorno en el que fue creado, no el entorno en el que se llama.

## Recursión

Es perfectamente válido que una función se llame a sí misma, siempre y cuando no lo haga tan a menudo que desborde la pila. Una función que se llama a sí misma se llama recursiva. La recursión permite que algunas funciones se escriban de una manera diferente. Toma, por ejemplo, esta función power, que hace lo mismo que el operador ** (exponenciación):

```js
function power(base, exponent) { 
	if (exponent == 0) { 
		return 1; 
	} else { 
		return base * power(base, exponent - 1); 
	} 
} 
console.log(power(2, 3)); 
// → 8
```

## Crecimiento de funciones

Hay dos formas más o menos naturales de introducir funciones en los programas.

La primera ocurre cuando te encuentras escribiendo código similar varias veces. Preferirías no hacer eso, ya que tener más código significa más espacio para que se escondan los errores y más material para que las personas que intentan entender el programa lo lean. Por lo tanto, tomas la funcionalidad repetida, encuentras un buen nombre para ella y la colocas en una función.

La segunda forma es que te das cuenta de que necesitas alguna funcionalidad que aún no has escrito y que suena como si mereciera su propia función.

Comienzas por nombrar la función, luego escribes su cuerpo. Incluso podrías comenzar a escribir código que use la función antes de definir la función en sí.

Lo difícil que es encontrar un buen nombre para una función es una buena indicación de lo claro que es el concepto que estás tratando de envolver.

¿Qué tan inteligente y versátil debería ser nuestra función? Podríamos escribir cualquier cosa, desde una función terriblemente simple que solo puede rellenar un número para que tenga tres caracteres de ancho hasta un sistema de formato de números generalizado complicado que maneje números fraccionarios, números negativos, alineación de puntos decimales, relleno con diferentes caracteres, y más.

Un principio útil es abstenerse de agregar ingenio a menos que estés absolutamente seguro de que lo vas a necesitar. Puede ser tentador escribir “marcos de trabajo” generales para cada trozo de funcionalidad que te encuentres. Resiste esa tentación. No lograrás hacer ningún trabajo real: estarás demasiado ocupado escribiendo código que nunca usas.

## Funciones y efectos secundarios

Las funciones pueden dividirse aproximadamente en aquellas que se llaman por sus efectos secundarios y aquellas que se llaman por su valor de retorno (aunque también es posible tener efectos secundarios y devolver un valor).

Una función pura es un tipo específico de función productora de valor que no solo no tiene efectos secundarios, sino que tampoco depende de efectos secundarios de otro código, por ejemplo, no lee enlaces globales cuyo valor podría cambiar. Una función pura tiene la agradable propiedad de que, al llamarla con los mismos argumentos, siempre produce el mismo valor (y no hace nada más). Una llamada a tal función puede sustituirse por su valor de retorno sin cambiar el significado del código. Cuando no estás seguro de que una función pura esté funcionando correctamente, puedes probarla llamándola y saber que si funciona en ese contexto, funcionará en cualquier otro. Las funciones no puras tienden a requerir más andamiaje para probarlas.

Aún así, no hay necesidad de sentirse mal al escribir funciones que no son puras. Los efectos secundarios a menudo son útiles. No hay forma de escribir una versión pura de console.log, por ejemplo, y es bueno tener console.log. Algunas operaciones también son más fáciles de expresar de manera eficiente cuando usamos efectos secundarios.