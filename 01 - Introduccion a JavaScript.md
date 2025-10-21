# Minitutorial JavaScript (básico)

## Introducción a JavaScript para Frontend

**JavaScript es un lenguaje de Scripting utilizado en el lado del cliente** para darle dinamismo a las páginas webs. Este lenguaje está pensado para ser interpretado y ejecutado en los navegadores modernos, aunque con el correr de los años, también se ha desarrollado en otras plataformas como servidores y entornos locales gracias a un runtime llamado **Node.JS**.

Hoy en día JavaScript representa un lenguaje sumamente demandado por su versatilidad y su capacidad de ser empleado en muchos ambitos y no solo en los navegadores.

## ¿Cómo empezar?

Basicamente, para utilizar JavaScript lo primero que debemos hacer es crear un archivo `HTML` donde vamos a implementar JS.

Hay tres formas de implementarlo en HTML:

1. **En línea:** dentro de una etiqueta HTML.
2. **Dentro de la etiqueta Script**: escribiendo dentro de la etiqueta script todo el Script de JS.
3. **En un archivo externo**: utilizando la etiqueta `<script src="documento.js"></script>`

## Variables

### Concepto

Se trata de un espacio en memoria asignado para guardar un valor determinado.

### Tipos de datos:

Existen varios tipos de datos que pueden ser almacenados en las variables estos son:

- **String**: se trata de cadenas de texto se escribe entre "" o '' o ``
- **number**: se trata de números, estos pueden ser enteros o con decimales.
- **Boolean**: se trata de un tipo de dato que puede ser `true` o `false`.

### Casos especiales:

Existen varios casos donde no tenemos un tipo de dato definido estos son:

- **undefined**: este se da cuando la variable a la que se intenta acceder no está inicializada.
- **Null**: es una asignación explícita que indica que la variable no tiene ningún valor.
- **NaN**: Significa `Not a number`, es un valor que se da cuando operamos un número con otro dato que no lo es, ejemplo si intentamos sumar un número y un string.

### Declaración de las variables:

Recordemos que JS es un lenguaje de tipado dinámico y débilmente tipado, por lo que no necesitamos aclarar el tipo de variable que vamos a declarar. Si bien existe la posibilidad de cambiar el tipo de tipado empleando TypeScript que luego será compilado a JS, en JS puro no es necesario.

Existen tres formas de declarar una variable:

- **var**: son variables con Scope de función (no siempre global).
- **let**: son variables con Scope limitado al lugar donde se declara.
- **const**: Se utiliza para declarar constantes, es decir, variables cuyo valor no puede ser reasignado después de su inicialización.

```js
let numero1 = 11;
var numero2 = 10;
const numero3 = 15;

const nombre = "Franco",
  apellido = "Vaccari";
```

## Pedir datos al usuario y mostrarlos por consola

Para poder pedir datos y almacenarlos en variables para luego mostrarlos en consola utilizamos dos formas:

- **prompt('mensaje')**: es una función que permite que el usuario introduzca un dato.
- **console.log()**: sirve para mostrar un mensaje en consola.
- **alert()**: muestra un mensaje en forma de cartel emergente.

## Operadores en JS

### Operadores de asignación

son operadores que sirven para asignar valores a las variables

| **Nombre**                                          | **Implementación** | **Significado** |
| --------------------------------------------------- | ------------------ | --------------- |
| Asignación                                          | x = y              | x = y           |
| Asignación de adición                               | x += y             | x = x + y       |
| Asignación de sustracción                           | x -= y             | x = x-y         |
| Asignación de multiplicación                        | x \*= y            | x = x \* y      |
| Asignación de división                              | x /= y             | x = x / y       |
| Asignación de resto                                 | x %= y             | x = x % y       |
| Asignación de exponente                             | x \*\*= y          | x = x \*\* y    |
| Asignación de desplazamiento izquierdo              | x << = y           | x = x<<y        |
| Asignación de desplazamiento derecho                | x >>= y            | x = x >> y      |
| Asignación sin signo de desplazamiento a la derecha | x >>>= y           | x = x >>> y     |
| Asignación and                                      | x &= y             | x = x & y       |
| Asignación xor                                      | x ^= y             | x = x^y         |
| Asignación or                                       | x \|= y            | x = x \| y      |

### Operadores aritméticos

| **Nombre**                                      | **Implementación** | **Significado**           |
| ----------------------------------------------- | ------------------ | ------------------------- |
| Operador Suma, resta, multiplicación y división | + - \* /           | n = x + y                 |
| Adición                                         | ++                 | x++ suma 1 al valor de x  |
| sustracción                                     | --                 | x-- resta 1 al valor de x |
| Exponente                                       | \*\*               | n = x\*\*y x elevado a y  |

### Operadores de comparación

| **Nombre**                    | **Implementación** | **Significado** |
| ----------------------------- | ------------------ | --------------- |
| Igual                         | ==                 | x == y          |
| Exactamente igual             | ===                | x === y         |
| Distinto                      | !=                 | x != y          |
| Exactamente distinto          | !==                | x !== y         |
| mayor y menor que             | > <                | x > y x < y     |
| mayor o igual y menor o igual | >= <=              | x >= y x <= y   |

### Operadores Lógicos

| **Nombre** | **Implementación** | **Significado**                |
| ---------- | ------------------ | ------------------------------ |
| AND        | &&                 | x && z x es true y z es true   |
| OR         | \|\|               | x \|\| z x es true o z es true |
| NOT        | !                  | !x x no es lo que deberia ser  |

## Concatenación de Strings

para unir dos string debemos utilizar la concatenación

```js
const nombre = "Franco";
const apellido = "Vaccari";

const nombreCompleto = nombre + apellido; // FrancoVaccari
let nombreCompleto = `El nombre completo es ${nombre} ${apellido}`; // El nombre completo es Franco Vaccari
```

## Condicionales

Para usar los condicionales utilizaremos los operadores lógicos y de comparación

algunos ejemplos

```js
if (x) {
} // si x es true

if (x > y) {
} // si x > y

if (x == y) {
} // si x  es igual a y

if (x === y) {
} // si x e y son estrictamente iguales

if (x <= y) {
} // si x es menor o igual que y

if (x != z) {
} // si x es distinto a z

if (x < y && z == "hola") {
} // si x  es menor que y y además z es igual a hola

if (x !== y || z == null) {
} // si x  es estrictamente distinto a y o z es nulo
```

podemos además tener estructuras más complejas

```js
if (x == z) {
  // se ejecuta si la condición se cumple
} else {
  // se ejecuta si la condición no se cumple
}

if (x == z) {
  //se ejecuta si la condición se cumple
} else if (x >= z) {
  //se ejecuta si la condición no se cumple y si la segunda se cumple
} else {
  //es opcional y se puede implementar si ninguna de las condiciones se cumplen
}
```

## Switch

El switch evalúa un valor determinado para una variable

```js
const trimestre = "2do";

switch (trimestre) {
  case "1er":
    console.log("primer trimestre");
    break;
  case "2do":
    console.log("segundo trimestre");
    break;
  case "3er":
    console.log("tercer trimestre");
    break;
  default:
    console.log("vacaciones");
    break;
}
```

## Operadores Ternarios

Se trata de otra estructura condicional, esta resume todo en una simple línea de código y es muy utilizada en Frameworks para el renderizado condicional.

```js
const error = "error en la base de datos";

error ? console.log(error) : console.log("ok");
```

> el operador ternario utiliza condición ? exp1 : exp2
