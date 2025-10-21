# Minitutorial JS parte 2

## Arreglos

Los arrays o arreglos son una colección de datos diferentes dentro de un espacio de memoria, los arreglos pueden tener diferentes elementos y estos tienen una posición dentro del arreglo comenzanod desde el cero.

```js
const arr = ["Hola", 1, 552.3, true];
console.log(arr[0]); //mostrará la palabra Hola por consola

//Array asiciativo

const arr = {
  nombre: "Franco",
  apellido: "Vaccari",
  edad: 33,
};

console.log(arr["nombre"]); // mostrará el nombre por consola
```

## Bucles

En ocaciones necesitamos que un trozo de código se repita varias veces para para lograr un resultado, para ello empleamos una estructura de bucle.
estas pueden ser:

- While
- do While
- For

```js
const numero = 0;
while (numero < 10) {
  //código a ejecutarse
  numero++;
}

const numero = 0;
do {
  //código a ejecutarse
  numero++;
} while (numero < 10);

for (let i = 0; i < 10; i++) {
  //código a ejecutarse
}
```

Iteración de un array

```js
const nombres = ["Franco", "Jorge", "Leandro"];

for (nombre of nombres) {
  console.log(nombre);
}

// alternativa más aceptada

nombres.map((nombre) => {
  console.log(nombre);
});
```

## Funciones

una función es un trozo de código reutilizable en cualquier parte del script. Esto se usa para generar ménos líneas de código y que sea más organizado.

las funciones tienen una estructura, estas pueden ser declaradas de dos formas, con la palabra reservada function, el nombre y los parámetros entre paréntesis y luego entre llaves el contenido a ejecutarse

```js
function sumar(n1, n2) {
  console.log(n1 + n2);
}
```

También en las versiones más nuevas de JS se implementan las funciones flecha. En ellas la estructura parte de una variable a la cual se le asigna una función anónima.

```js
const sumar = (n1, n2) => {
  console.log(n1 + n2);
};
```
