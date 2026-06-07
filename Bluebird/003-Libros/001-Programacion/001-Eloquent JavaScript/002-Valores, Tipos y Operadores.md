#JavaScript
## Números

Cualquier tipo de número

Aritmética: Se puede aplicar entre dos nómeros suma, resta, multiplicación, división y modulo.

Números especiales: Infinity, -Infinity y NaN (Not a Number)

## Cadenas

Utilizan Unicode para cada caracter.

Se puede definir con comillas simples, comillas dobles o acentos graves.

```js
`En el mar` 
"Acostado en el océano" 
'Flotando en el océano'
```

Algunos caracteres pueden ser dificiles de escribir y se necesita \ para acceder a estas como el salto de línea \n.

El simbolo de + se utiliza para concatenar texto.

Y la definición de texto con acentos graves permite agregar cálculo del resultado como :

```js
`la mitad de 100 es ${100 / 2}`
```

Que produce : *“la mitad de 100 es 50”*
## Operadores unarios

No todos los operadores son símbolos. Algunos se escriben como palabras. Un ejemplo es el operador typeof, que produce un valor de cadena que indica el tipo del valor que le proporcionas.

```js
console.log(typeof 4.5) 
// → number 
console.log(typeof "x") 
// → string
```

Los operadores que utilizan dos valores se llaman operadores binarios, mientras que aquellos que toman uno se llaman operadores unarios.

## Valores booleanos

Es un tipo de dato que tiene JavaScript que tiene solo dos valores true y false.

### Comparación

Se utiliza para hacer comparación entre valores como:

```js
console.log(3 > 2) 
// → true 
console.log(3 < 2) 
// → false
console.log("Aardvark" < "Zoroaster") 
// → true
console.log("Granate" != "Rubí") 
// → true 
console.log("Perla" == "Amatista") 
// → false
```

Cuando comparas NaN == NaN no es igual a si mismo.

### Operadores lógicos

JavaScript permite 3 operadores lógicos, and como && , or como || y not con !.

```js
console.log(true && false) 
// → false 
console.log(true && true) 
// → true
console.log(false || true) 
// → true 
console.log(false || false) 
// → false
console.log(!false) 
// → true 
```

Esto puedes realizar la combinación que se necesite para realizar la operación. Pero siempre tener en cuenta que se deben comparar valores booleanos ya sea resultados de la comparación o si de por si son booleanas.

El último operador lógico que veremos no es unario ni binario, sino ternario, operando en tres valores. Se escribe con un signo de interrogación y dos puntos, así:

```js
console.log(true ? 1 : 2); 
// → 1
console.log(false ? 1 : 2); 
// → 2
```

Este se llama el operador condicional (o a veces simplemente el operador ternario ya que es el único operador de este tipo en el lenguaje).

## Valores vacíos

Hay dos valores especiales, escritos **null** y **undefined**, que se utilizan para denotar la ausencia de un valor significativo.

La diferencia en el significado entre undefined y null es un accidente del diseño de JavaScript, y la mayoría de las veces no importa.

## Conversión automática de tipos

```js
console.log(8 * null) 
// → 0
console.log("5" - 1) 
// → 4 
console.log("5" + 1) 
// → 51 
console.log("five" * 2) 
// → NaN 
console.log(false == 0) 
// → true
```

Cuando se aplica un operador al tipo de valor “incorrecto”, JavaScript convertirá silenciosamente ese valor al tipo que necesita, utilizando un conjunto de reglas que a menudo no son las que deseas o esperas.

Esto se llama coerción de tipos.

Cuando no deseas que ocurran conversiones de tipo, hay dos operadores adicionales: 

``` js
=== 
!==
```

El primero prueba si un valor es precisamente igual al otro, y el segundo prueba si no es precisamente igual.

### Cortocircuito de operadores lógicos

El operador **||,** devolverá el valor de su izquierda cuando ese valor pueda convertirse en true y devolverá el valor de su derecha de lo contrario.

Se puede aprovechar esta funcionalidad para asignar valores por defecto cuándo la variable de la izquierda es **null**.

``` js
console.log(null || "usuario") 
// → usuario 
console.log("Agnes" || "usuario") 
// → Agnes
```

Las reglas para convertir cadenas y números en valores Booleanos establecen que 0, **NaN** y la cadena vacía ("") cuentan como false, mientras que todos los demás valores cuentan como true.

El operador **??** se asemeja a **||**, pero devuelve el valor de la derecha solo si el de la izquierda es **null** o **undefined**, no si es algún otro valor que se pueda convertir en false. A menudo, este comportamiento es preferible al de **||.**

``` js
console.log(0 || 100); 
// → 100 
console.log(0 ?? 100); 
// → 0 
console.log(null ?? 100); 
// → 100
```

El operador **&&** funciona de manera similar pero en sentido contrario. Cuando el valor a su izquierda es algo que se convierte en false, devuelve ese valor, y de lo contrario devuelve el valor de su derecha.