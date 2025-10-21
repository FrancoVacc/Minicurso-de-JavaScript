# Programación Orientada a Objetos en JS

Como en otros lenguajes de programación, en Js también podemos implemetar POO para tener mejor organizado y estructurado el código.

Recordemos que en POO trabajamos con:

- Clases
- Atributos
- Métodos
- Objetos (instancias de las clases)
- Extensiones
- Herencia
- Polimorfismo

## Declaración de una clase en JS

```js
class Persona {
  constructor(nombre, apellido, edad) {
    this.nombre = nombre;
    this.apellido = apellido;
    this.edad = edad;
  }

  verInfo() {
    console.log(
      `nombre: ${this.nombre}, apellido: ${this.apellido}, edad: ${this.edad}`
    );
  }
}

//instancia

const persona = new Persona("Franco", "Vaccari", 33);
persona.verInfo(); //accedemos al método
```

### Extensión de variables

```js
class Persona {
  constructor(nombre, apellido, edad) {
    this.nombre = nombre;
    this.apellido = apellido;
    this.edad = edad;
  }

  verInfo() {
    console.log(
      `nombre: ${this.nombre}, apellido: ${this.apellido}, edad: ${this.edad}`
    );
  }
}

class Alumno extends Persona {
  constructor(nombre, apellido, edad, curso, year) {
    super(nombre, apellido, edad); //accede a la herencia
    this.curso = curso;
    this.year = year;
  }

  //Métodos Setter permite cambiar información
  cambiarCurso(nuevoCurso) {
    this.curso = nuevoCurso;
  }

  //Método Getter obtiene información
  obtenerInfo() {
    console.log(
      `nombre: ${this.nombre}, apellido: ${this.apellido}, edad: ${this.edad}, curso: ${this.curso}, year: ${this.year}`
    );
  }

  // Métodos Estáticos

  static obtenerEscuela() {
    console.log(`Todos los alumnos pertenecen a la escuela comercio`);
  }
}

const nombre = "Juan";
const apellido = "Pérez";
const edad = 20;
const curso = "2do";
const year = 2024;

const alumno = new Alumno(nombre, apellido, edad, curso, year);

alumno.cambiarCurso("3ro");
alumno.obtenerInfo();
Alumno.obtenerEscuela(); //sin instanciar la clase en un objeto
```

# TODO EN JS ES UN OBJETO

Por ello podemos acceder a métodos en las distintas instancias por ejemplo si declaramos una variable de tipo string esta tendrá metodos

## Métodos de String

### Creación y propiedades básicas

- String() – Crea un objeto String.
- length – Devuelve la longitud de la cadena.
  - indexOf(searchValue, fromIndex) – Devuelve el índice de la primera aparición.

### Búsqueda y coincidencias

- charAt(index) – Devuelve el carácter en la posición especificada.
- charCodeAt(index) – Devuelve el código Unicode del carácter.
- codePointAt(pos) – Devuelve el punto de código Unicode de un carácter.
  -indexOf(searchValue, fromIndex) – Devuelve el índice de la primera aparición.
- lastIndexOf(searchValue, fromIndex) – Devuelve el índice de la última aparición.
- includes(searchString, position) – Devuelve true si la cadena contiene el texto indicado.
- startsWith(searchString, position) – Comprueba si empieza con la subcadena.
- endsWith(searchString, length) – Comprueba si termina con la subcadena.
- match(regexp) – Devuelve las coincidencias con una expresión regular.
- matchAll(regexp) – Devuelve un iterador con todas las coincidencias (ES2020).
- search(regexp) – Busca una expresión regular y devuelve el índice de la primera coincidencia.

### Extracción y seccionamiento

- slice(beginIndex, endIndex) – Extrae una parte de la cadena sin modificar la original.
- substring(startIndex, endIndex) – Extrae caracteres entre índices.
- substr(start, length)(obsoleto, usar slice o substring)

### Reemplazo y manipulación

- replace(searchValue, replaceValue) – Reemplaza texto por otro valor o patrón.
- replaceAll(searchValue, replaceValue) – Reemplaza todas las apariciones (ES2021).
- toLowerCase() – Convierte a minúsculas.
- toUpperCase() – Convierte a mayúsculas.
- toLocaleLowerCase() – Convierte a minúsculas según la configuración regional.
- toLocaleUpperCase() – Convierte a mayúsculas según la configuración regional.
- normalize(form) – Normaliza la cadena Unicode.
- trim() – Elimina espacios en ambos extremos.
- trimStart() / trimLeft() – Elimina espacios al inicio.
- trimEnd() / trimRight() – Elimina espacios al final.
- padStart(targetLength, padString) – Rellena al inicio hasta alcanzar la longitud deseada.
- padEnd(targetLength, padString) – Rellena al final hasta alcanzar la longitud deseada.
- repeat(count) – Repite la cadena el número de veces indicado.

### Concatenación

- concat(str1, str2, ...) – Concatena cadenas (aunque se recomienda usar + o template strings).

### Conversión y representación

- toString() – Devuelve la cadena en formato de texto.
- valueOf() – Devuelve el valor primitivo de un objeto String.
- toLocaleString() – Devuelve una representación localizada.

### División y arrays

- split(separator, limit) – Divide la cadena en un array según un separador.

### Internacionalización (Intl)

(no son métodos directos de String, pero se usan con texto)

- localeCompare(compareString, locales, options) – Compara cadenas según el idioma.

### Etiquetas de template literals (para funciones)

(no son métodos, pero importantes para strings en ES6+)

- Tagged templates → funciones que procesan plantillas literales

```js
function tag(strings, ...values) {
  /* ... */
}
tag`Hola ${nombre}`;
```

## Métodos de Array

### Creación y propiedades básicas

- Array() – Crea un nuevo array.
- Array.of(...items) – Crea un array con los elementos pasados.
- Array.from(iterable, mapFn, thisArg) – Crea un array desde un iterable o similar a un array.
- length – Devuelve o establece la longitud del array.
- isArray(value) – Comprueba si un valor es un array.

### Búsqueda y comprobación

- includes(valueToFind, fromIndex) – Comprueba si el valor existe.
- indexOf(value, fromIndex) – Devuelve el índice de la primera aparición.
- lastIndexOf(value, fromIndex) – Devuelve el índice de la última aparición.
- find(callback, thisArg) – Devuelve el primer elemento que cumple la condición.
- findIndex(callback, thisArg) – Devuelve el índice del primer elemento que cumple la condición.
- findLast(callback, thisArg) – Devuelve el último elemento que cumple la condición (ES2023).
- findLastIndex(callback, thisArg) – Devuelve el índice del último elemento que cumple la condición (ES2023).
- some(callback, thisArg) – Devuelve true si al menos uno cumple la condición.
- every(callback, thisArg) – Devuelve true si todos cumplen la condición.

### Extracción, copia y corte

- slice(start, end) – Devuelve una copia parcial del array.
- splice(start, deleteCount, ...items) – Modifica el array agregando o quitando elementos.
- copyWithin(target, start, end) – Copia una parte dentro del mismo array.
- flat(depth) – Aplana arrays anidados hasta la profundidad indicada.
- flatMap(callback, thisArg) – Mapea y aplana en un solo paso.
- toSpliced(start, deleteCount, ...items) – Como splice, pero no muta el array (ES2023).

### Iteración y transformación

- forEach(callback, thisArg) – Ejecuta una función por cada elemento.
- map(callback, thisArg) – Crea un nuevo array con los resultados de aplicar una función.
- filter(callback, thisArg) – Crea un nuevo array con los elementos que cumplen la condición.
- reduce(callback, initialValue) – Acumula un valor recorriendo el array.
- reduceRight(callback, initialValue) – Igual que reduce, pero de derecha a izquierda.
- toReversed() – Devuelve una versión invertida sin mutar el array (ES2023).
- toSorted(compareFn) – Devuelve una versión ordenada sin mutar el array (ES2023).
- with(index, value) – Devuelve una copia del array con el elemento reemplazado (ES2023).

### Orden y reversa

- sort(compareFn) – Ordena los elementos (muta el array).
- reverse() – Invierte el orden (muta el array).

### Inserción y eliminación

- push(...items) – Agrega elementos al final y devuelve la nueva longitud.
- pop() – Elimina el último elemento y lo devuelve.
- unshift(...items) – Agrega elementos al inicio y devuelve la nueva longitud.
- shift() – Elimina el primer elemento y lo devuelve.

### Unión, separación y cadenas

- concat(...arrays) – Une arrays y devuelve uno nuevo.
- join(separator) – Une todos los elementos en una cadena.
- toString() – Devuelve los elementos como cadena separados por comas.
- toLocaleString() – Devuelve una representación localizada.

### Iteradores y utilidades avanzadas

- entries() – Devuelve un iterador con pares [índice, valor].
- keys() – Devuelve un iterador con los índices.
- values() – Devuelve un iterador con los valores.
- at(index) – Devuelve el elemento en el índice, soporta índices negativos (ES2022).
- fill(value, start, end) – Rellena con un valor los elementos entre posiciones.
- fromAsync(asyncIterable) – Crea un array a partir de un iterable asíncrono (ES2024).

### Comparación y nuevos métodos inmutables (ES2023+)

- toSpliced() – Versión inmutable de splice().
- toSorted() – Versión inmutable de sort().
- toReversed() – Versión inmutable de reverse().
- with(index, value) – Devuelve un array con un valor reemplazado sin mutar.
