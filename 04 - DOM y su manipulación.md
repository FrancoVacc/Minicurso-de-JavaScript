# DOM - Document Object Model

es la interfaz que contiene los elementos estándares representados en HTML y permite trabajar con JS.

El DOM está formado por:

- **Nodos**: son las Etiquetas HTML que pueden ser capturadas con JS y modificadas.
  este cuenta con características - Document: es el nodo raíz a partir del cual se derivan todos los demás - element: nodos definidos por etiquetas HTML - text: el texto dentro del nodo - attribute: los atributos del nodo

## Capturar un Nodo con JS

para poder manipular un nodo en js es necesario que en html tengamos lo siguiente

```html
<div id="container">
  <p id="texto">hola que tal</p>
</div>
```

```js
const texto = document.getElementById("texto"); //podremos manipular el nodo accediendo a la variable texto
```

además de `getElementById()` existen otros

- `getElementByTagName()`
- `querySelector()`
- `querySelectorAll()`

## Métodos para definir atributos

```html
<div id="container">
  <p id="texto">hola que tal</p>
</div>
```

```js
const texto = document.getElementById("texto"); //podremos manipular el nodo accediendo a la variable texto
texto.setAttribute("type", "text"); //le coloca el atributo type
texto.getAttribute("type"); //obtiene el valor
texto.removeAttribute("type"); //Le quita el atributo
```

### Atributos Style

Para alterar un stilo de un componente lo podremos hacer de la siguiente manera

```html
<div id="container">
  <p id="texto">hola que tal</p>
</div>
```

```js
const texto = document.getElementById("texto");
texto.style.color = "#ed2929ff";
```

### Lista de clases

Muchas veces ya tenemos preparado un archivo css para trabajar con nuestros elementos HTML, y muchas veces necesitamos aplicar o quitar estos estilos a los elementos a la hora de renderizar parte de nuestro documento. Para ello utilizamos los atributos de lista de clases

```html
<div id="cartel">
  <h2>Error</h2>
</div>
```

```css
.show {
  width: 70%;
  margin: 10px auto;
}
```

```js
const cartel = document.getElementById("cartel");

cartel.classList.add("show"); //añade la clase show al cartel
cartel.classList.remove("show"); //Quita la clase show al cartel
cartel.classList.toggle("show"); //Quita o añade la calase según esté o no
```

### Obtención y modificación del contenido de los elementos

Cuando queremos editar el contenido de un elemento del HTML, agregando o quitando contenido de forma variable. Esto nos viene bien para renderizar contenido variable.
Usaremos:

- textContent: muestra el texto contenido en el elemento.
- innerHTML: devuelve el contenido HTML de un elemento.

podremos agregar contenido al html de la siguiente manera

```html
<div id="container"></div>
```

> En este caso el contenedor no contiene nada, pero podemos agregarle contenido usando los siguientes métodos

```js
const container = document.getElementById("container");

container.innerHTML = "<h1>Título del container</h1>";
```

> Esta no es la mejor forma de hacer esto pero funciona y es útil bajo algunas circunstancias

## Creación de Nodos

La creación de nodos es una forma más ordenada y pura de hacer lo que hicimos anteriormente, para evitar inyectar HTML en forma de texto.
Retomemos el ejemplo:

```html
<div id="container"></div>
```

> supongamos que queremos insertar en el container un párrafo con el nombre del usuario

```js
//Capturamos el container
const container = document.getElementById("container");

//creamos el contenido
const parrafo = document.createElement("p");
const textoParrafo = document.createTextNode("Bienvenido Franco");

//Asignamos el contenido a sus padres
parrafo.appendChild(textoParrafo);
container.appendChild(parrafo);
```

como resultado vamos a obtener

```html
<div id="container">
  <p>Bienvenido Franco</p>
</div>
```

Otra manera es trabajando con fragmentos, es ideal cuando debemos insertar varios elementos.

```html
<ul id="lista"></ul>
```

```js
const lista = document.getElementById("lista");
const fragmento = document.createDocumentFragment();

const datos = ["Franco", "Jorge", "Roberto", "María"];

datos.map((dato) => {
  const listItem = document.createElement("li");
  listItem.innerText = dato;
  fragmento.appendChild(listItem);
});

lista.appendChild(fragmento);
```

resultado

```html
<ul id="lista">
  <li>Franco</li>
  <li>Jorge</li>
  <li>Roberto</li>
  <li>María</li>
</ul>
```
