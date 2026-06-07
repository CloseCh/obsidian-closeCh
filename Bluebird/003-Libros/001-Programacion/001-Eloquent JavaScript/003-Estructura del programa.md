#JavaScript 

## Expresiones y declaraciones

Un fragmento de código que produce un valor se llama una expresión.

Cada valor que está escrito literalmente (como 22 o "psicoanálisis") es una expresión.

Una expresión entre paréntesis también es una expresión, al igual que un operador binario aplicado a dos expresiones o un operador unario aplicado a uno.

El tipo más simple de declaración es una expresión con un punto y coma al final. Este es un programa: 
```js
1; 
!false;
```

Lo que es un programa inútil que no hace nada. Una expresión puede conformarse con 22 simplemente producir un valor, que luego puede ser utilizado por el código que la contiene.

Sin embargo, una declaración se mantiene por sí misma, por lo que si no afecta al mundo, es inútil.

Puede mostrar algo en la pantalla, como con console.log, o cambiar el estado de la máquina de una manera que afectará a las declaraciones que vienen después de ella. Estos cambios se llaman **efectos secundarios**.

## Bindings

Para atrapar y retener valores, JavaScript proporciona una cosa llamada un enlace, o variable:

```js
let caught = 5 * 5;
```

Cuando un enlace apunta a un valor, eso no significa que esté atado a ese valor para siempre. El operador = se puede usar en cualquier momento en enlaces existentes para desconectarlos de su valor actual y hacer que apunten a uno nuevo:

```js
let mood = "light"; 
console.log(mood); 
// → light 
mood = "dark"; 
console.log(mood); 
// → dark
```

Debes imaginarte los enlaces como tentáculos en lugar de cajas. No contienen valores; los agarran—dos enlaces pueden hacer referencia al mismo valor.

Otro ejemplo:
```js
var name = "Ayda"; 
const greeting = "¡Hola "; 
console.log(greeting + name); 
// → ¡Hola Ayda
```

La primera de estas, var (abreviatura de “variable”), es la forma en que se 24 declaraban los enlaces en JavaScript anterior a 2015, cuando aún no existía let. Se comporta de manera extraña en algunas situaciones.

La palabra const significa constante. Define un enlace constante, que apunta al mismo valor mientras exista. Esto es útil para enlaces que solo dan un nombre a un valor para poder referirse fácilmente a él más tarde.

## Nombres de enlaces

Los nombres de enlaces pueden ser cualquier secuencia de una o más letras. Los dígitos pueden formar parte de los nombres de enlaces, catch22 es un nombre válido, por ejemplo, pero el nombre no puede empezar con un dígito. 

Un nombre de enlace puede incluir signos de dólar ($) o subrayados (_), pero no otros signos de puntuación o caracteres especiales. Palabras con un significado especial, como let, son palabra clave, y no pueden ser usadas como nombres de enlaces. 

También hay una serie de palabras que están “reservadas para su uso” en futuras versiones de JavaScript, las cuales tampoco se pueden usar como nombres de enlaces. La lista completa de palabras clave y palabras reservadas es bastante larga: 

break case catch class const continue debugger default delete do else enum export extends false finally for function if implements import interface in instanceof let new package private protected public return static super switch this throw true try typeof var void while with yield

## El entorno

La colección de enlaces y sus valores que existen en un momento dado se llama **entorno**.

## Funciones

Muchos de los valores proporcionados en el entorno predeterminado tienen el tipo de función. Una función es un fragmento de programa envuelto en un valor.

Por ejemplo, en un entorno de navegador, el enlace prompt contiene una función que muestra un pequeño cuadro de diálogo pidiendo la entrada del usuario. Se utiliza de la siguiente manera:

![[example function.png]]

Ejecutar una función se llama invocar, llamar, o aplicar la función. Puedes llamar una función poniendo paréntesis después de una expresión que produce un valor de función. Usualmente usarás directamente el nombre del enlace que contiene la función. Los valores entre paréntesis se le pasan al programa dentro de la función. 

En el ejemplo, la función prompt utiliza la cadena que le pasamos como el texto a mostrar en el cuadro de diálogo. Los valores dados a las funciones se llaman argumentos. Diferentes funciones pueden necesitar un número diferente o diferentes tipos de argumentos.

## Valores de retorno

Mostrar un cuadro de diálogo o escribir texto en la pantalla es un efecto secundario. Muchas funciones son útiles debido a los efectos secundarios que producen.

Las funciones también pueden producir valores, en cuyo caso no necesitan tener un efecto secundario para ser útiles.

Cuando una función produce un valor, se dice que retorna ese valor. Cualquier cosa que produzca un valor es una expresión en JavaScript, lo que significa que las llamadas a funciones se pueden utilizar dentro de expresiones más grandes.

## Control de flujo

Cuando tu programa contiene más de una sentencia, las sentencias se ejecutan como si fueran una historia, de arriba hacia abajo.

Aquí está la representación esquemática bastante trivial del flujo de control en línea recta:

![[Linea recta.png]]

### Ejecución condicional

No todos los programas son caminos rectos. Podríamos, por ejemplo, querer crear una carretera ramificada donde el programa tome la rama adecuada basada en la situación en cuestión. Esto se llama ejecución condicional.

![[Condicional.png]]

La ejecución condicional se crea con la palabra clave if en JavaScript. En el caso simple, queremos que cierto código se ejecute si, y solo si, una cierta condición es verdadera.

Por ejemplo, podríamos querer mostrar el cuadrado de la entrada solo si la entrada es realmente un número:

```js
let elNumero = Number(prompt("Elige un número")); 
if (!Number.isNaN(elNumero)) { 
	console.log("Tu número es la raíz cuadrada de " + elNumero * elNumero); 
}
```

A menudo no solo tendrás código que se ejecuta cuando una condición es verdadera, sino también código que maneja el otro caso. Esta ruta alternativa está representada por la segunda flecha en el diagrama. Puedes usar la palabra clave else, junto con if, para crear dos caminos de ejecución alternativos y separados:

```js
let elNumero = Number(prompt("Elige un número")); 
if (!Number.isNaN(elNumero)) { 
	console.log("Tu número es la raíz cuadrada de " + elNumero * elNumero); 
} else { 
	console.log("Oye. ¿Por qué no me diste un número?"); 
}
```

Si tienes más de dos caminos para elegir, puedes “encadenar” múltiples pares if/else. Aquí tienes un ejemplo:

```js
let num = Number(prompt("Escoge un número")); 

if (num < 10) { 
	console.log("Pequeño"); 
} else if (num < 100) { 
	console.log("Mediano"); 
} else { 
	console.log("Grande"); 
}
```

### Bucles while y do

Cuando necesitas hacer código repetitivo como este:
```js
console.log(0); 
console.log(2); 
console.log(4); 
console.log(6); 
console.log(8); 
console.log(10); 
console.log(12);
```

Eso funciona, pero la idea de escribir un programa es hacer menos trabajo, no más. Si necesitáramos todos los números pares menores que 1,000, este enfoque sería inviable.

Lo que necesitamos es una manera de ejecutar un fragmento de código múltiples veces. Esta forma de control de flujo se llama **bucle**.

![[Bucle.png]]

El código repetitivo anterior se podría expresar de la siguiente manera:

```js
let numero = 0; 
while (numero <= 12) { 
	console.log(numero);
	numero = numero + 2; 
}
```

Un statement que comienza con la palabra clave while crea un bucle. La palabra while va seguida de una expresión entre paréntesis y luego un enunciado, similar a if. El bucle sigue ejecutando ese enunciado mientras la expresión produzca un valor que se convierta en true al convertirse a Booleano.

Como ejemplo de algo realmente útil, ahora podemos escribir un programa que calcule y muestre el valor de 210 (2 elevado a la 10ª potencia). Usamos dos enlaces: uno para llevar un seguimiento de nuestro resultado y otro para contar cuántas veces hemos multiplicado este resultado por 2. El bucle comprueba si el segundo enlace ha alcanzado 10 aún y, si no, actualiza ambos enlaces.

```js
let result = 1; 
let counter = 0; 
while (counter < 10) { 
	result = result * 2; 
	counter = counter + 1; 
} 
console.log(result); 
// → 1024
```

Ten en cuenta que JavaScript también tiene un operador para la exponenciación (2 ** 10), que usarías para calcular esto en un código real, pero eso habría arruinado el ejemplo.

Un bucle **do** es una estructura de control similar a un bucle while. La única diferencia radica en que un bucle do siempre ejecuta su cuerpo al menos una vez, y comienza a probar si debe detenerse solo después de esa primera ejecución. Para reflejar esto, la prueba aparece después del cuerpo del bucle:

```js
let tuNombre; 
do { 
	tuNombre = prompt("¿Quién eres?"); 
} while (!tuNombre); 
console.log("Hola " + tuNombre);
```


### Bucles for

Muchos bucles siguen el patrón mostrado en los ejemplos de while. Primero se crea una variable de “contador” para rastrear el progreso del bucle. Luego viene un bucle while, generalmente con una expresión de prueba que verifica si el contador ha alcanzado su valor final. Al final del cuerpo del bucle, el contador se actualiza para rastrear el progreso.

Debido a que este patrón es tan común, JavaScript y lenguajes similares proporcionan una forma ligeramente más corta y completa, el bucle for:

```js
for (let numero = 0; numero <= 12; numero = numero + 2) { 
	console.log(numero); 
}
```

Este programa es exactamente equivalente al anterior ejemplo de impresión de números pares. La única diferencia es que todas las declaraciones relacionadas con el “estado” del bucle están agrupadas después de for.

Te permite instanciar una variable solamente usado en ese bucle siendo una línea más reducido de código.

### Saliendo de un bucle

Hacer que la condición del bucle produzca false no es la única forma en que un bucle puede terminar.

Puedes agregar un instrucción break para que salga antes de que cumpla la condición dicha.

```js
for (let actual = 20; ; actual = actual + 1) { 
	if (actual % 7 == 0) { 
		console.log(actual); 
		break; 
	} 
} 
// → 21
```

La construcción for en el ejemplo no tiene una parte que verifique el final del bucle. Esto significa que el bucle nunca se detendrá a menos que se ejecute la instrucción break dentro de él.

La palabra clave continue es similar a break en que influye en el progreso de un bucle. Cuando se encuentra continue en el cuerpo de un bucle, el control salta fuera del cuerpo y continúa con la siguiente iteración del bucle.

## Sangrado de Código

En los ejemplos, he estado agregando espacios delante de las sentencias que son parte de alguna otra sentencia más grande. Estos espacios no son necesarios: la computadora aceptará el programa perfectamente sin ellos. De hecho, incluso los saltos de línea en los programas son opcionales. Podrías escribir un programa como una sola línea larga si así lo deseas.

El papel de este sangrado dentro de los bloques es hacer que la estructura del código resalte para los lectores humanos. En el código donde se abren nuevos bloques dentro de otros bloques, puede volverse difícil ver dónde termina un bloque y comienza otro. Con un sangrado adecuado, la forma visual de un programa corresponde a la forma de los bloques dentro de él.

## Actualización concisa de enlaces

Especialmente al hacer bucles, un programa a menudo necesita “actualizar” un enlace para que contenga un valor basado en el valor anterior de ese enlace.

El siguiente código muestra dos formas de sumar un valor basado en el anterior:

```js
counter = counter + 1;
counter += 1;
```

Hay otros atajos: 

```js
counter -= 1; // resta 1
counter *= 2; // multiplica por 2
counter /= 2; // dividir por 2
counter++; // sumar 1
counter--; // restar 1
```


## Despachar un valor con switch

No es raro que el código luzca así:

```js
if (x == "valor1") accion1();
else if (x == "valor2") accion2();
else if (x == "valor3") accion3();
else accionPredeterminada();
```

Se puede substituir con la siguiente instrucción switch:

```js
switch (x) {
	case "valor1":
		accion1();
		break;
	case "valor2":
		accion2();
		break;
	case "valor3":
		accion3();
		break;
	default:
		accionPredeterminada();
}
```

Denota que se agrega un break en cada case que es un caso del  valor x, es necesario para que no siga la ejecución porque si no existe el break al ejecutar el accion1() puede validar el caso 2 y si cumple ejecutara el accion2(). y usando el break sale directo del switch sin sorpresas de ejecución.

## Capitalización

Hay un convención para nombrar los enlaces y es utilizar camelCase, que básicamente excepto la primera palabra los siguientes se capitalizan.

## Comentarios

En el código se puede agregar comentarios utilizando dos formas.

La que se ha visto con // que es comentario de una sola línea y /* \*/ que es comentario multilínea

```js
// comentario
hi

/* hi
Comentario 
multilínea
*/

hi
```

Son para poder dar explicación al código, aunque no siempre se vaya a usar, conviene para algunas decisiones de porque se ha puesto cierto código o porque se tiene que usar un +1 random en algún enlace.


