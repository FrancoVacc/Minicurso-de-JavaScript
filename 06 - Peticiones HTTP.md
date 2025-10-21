# Peticiones HTTP

una petición http nos permite enviar una request a un servicio externo a nuestro script de JS.
Para esto utilizamos un tipo de objeto especial llamado JSON (JavaScript Object Notation), estos JSON viajan y llegan a nuestro script para que podamos utilizar la información que traen dentro.

```json
{
  "nombre": "Franco",
  "apellido": "Vaccari",
  "edad": 33
}
```

Este objeto, aunque parece JavaScript en realidad es un formato estandar que puede ser utilizado en cualquier lenguaje de programación que lo soporte como PHP, Java, C# entre otros. Esto es perfecto para comunicar el frontend con el backend.

# Envio de Peticiones

las peticiones en JS tienen un tinte particular, ya que deben ser de caracter asíncrona para que JS no espera a la respuesta para cargar todo el documento.

Existen varias formas de realizar estas peticiones, algunas son más antiguas y dificiles de implementar que otras.

Existen en concreto tres formas

- Objeto XmlHttpRequest
- Fetch
- Axios

En concreto veremos Fetch de forma asíncrona y Axios para tener dos alternativas de las más comunes.

## Fetch

Fetch es una API de JS (ya viene incluída), que nos permite de forma nativa hacer peticiones HTTP y esperar una respuesta. Esto combinado con la asincronicidad, le da a JS la posibilidad de cargar en una web distintos elementos y procesar JSON.

### GET - Enviar peticion GET

```js
const getData = async () => {
  try {
    const res = await fetch("http://fakeapi.com/users");

    if (!res.ok) {
      throw new Error();
    }
    const json = await res.json();

    return json;
  } catch (error) {
    console.log(error);
  }
};
```

> Empleamos la estructura TryCatch para manejo de errores

Se usa además `await` antes de fetch y de la obtención del resultado para que JS espere a que esté el resultado, esto se hace así ya que es asíncrono.

### POST PUT DELETE - Envio de peticiones

Estas nos permitirán enviar información por ejemplo de formularios y demás a un backend utilizando un endpoint

```js
const API_URL = "https://api.ejemplo.com/items";

// POST
const crearItem = async (data) => {
  try {
    const res = await fetch(API_URL, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(data),
    });

    if (!res.ok) throw new Error(`Error ${res.status}`);
    const json = await res.json();
    console.log("Item creado:", json);
  } catch (error) {
    console.error("Error al crear item:", error.message);
  }
};

// PUT
const actualizarItem = async (id, data) => {
  try {
    const res = await fetch(`${API_URL}/${id}`, {
      method: "PUT",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(data),
    });

    if (!res.ok) throw new Error(`Error ${res.status}`);
    const json = await res.json();
    console.log("Item actualizado:", json);
  } catch (error) {
    console.error("Error al actualizar item:", error.message);
  }
};

// DELETE
const eliminarItem = async (id) => {
  try {
    const res = await fetch(`${API_URL}/${id}`, {
      method: "DELETE",
    });

    if (!res.ok) throw new Error(`Error ${res.status}`);
    console.log("Item eliminado correctamente");
  } catch (error) {
    console.error("Error al eliminar item:", error.message);
  }
};

// Ejemplos de uso:
crearItem({ nombre: "Nuevo producto", precio: 1200 });
actualizarItem(5, { nombre: "Producto actualizado", precio: 1500 });
eliminarItem(7);
```

## Axios

Axios es una librería de JS como tal no es parte en sí de JS sino que es de terceros, la ventaja es que simplifica mucho el trabajo de enviar peticiones a un endpoint y además se puede trabajar de forma asíncrona.

Te invito a revisar el GitHub de esta librería
[AXIOS](https://github.com/axios/axios)

Lo primero es incluír la librería dentro de tu proyecto en HTML de la siguiente manera

`<script src="https://cdn.jsdelivr.net/npm/axios@1.6.7/dist/axios.min.js"></script>`

esto siempre tiene que estar antes de tus archivos JS

### GET - peticiones GET con Axios

```js
const axiosGetData = async () => {
  try {
    const res = await axios("https://api.ejemplo.com/items");
    return res;
  } catch (error) {
    console.log(error);
  }
};
```

### POST PUT DELETE - Peticiones con axios

```js
const API_URL = "https://api.ejemplo.com/items";

// POST
const crearItem = async (data) => {
  try {
    const res = await axios.post(API_URL, data);
    console.log("Item creado:", res.data);
  } catch (error) {
    console.error("Error al crear item:", error.message);
  }
};

// PUT
const actualizarItem = async (id, data) => {
  try {
    const res = await axios.put(`${API_URL}/${id}`, data);
    console.log("Item actualizado:", res.data);
  } catch (error) {
    console.error("Error al actualizar item:", error.message);
  }
};

// DELETE
const eliminarItem = async (id) => {
  try {
    const res = await axios.delete(`${API_URL}/${id}`);
    console.log("Item eliminado:", res.data || "Operación exitosa");
  } catch (error) {
    console.error("Error al eliminar item:", error.message);
  }
};

// Ejemplos de uso:
crearItem({ nombre: "Nuevo producto", precio: 1200 });
actualizarItem(5, { nombre: "Producto actualizado", precio: 1500 });
eliminarItem(7);
```

Como vemos es mucho más simple realizar peticiones con Axios que con Fetch, la diferencia es que Axios necesita ser importada.

## Manejo de Datos - Destructuración

Cuando recibimos un objeto JSON es necesario extraer su información, esto es fácil a partir de las últimas versiones de JS ya que se maneja lo que se conoce como destructuración.

Esto no solo se utiliza para objetos, sino también para arreglos.

```js
const objeto = {
  nombre: "Franco",
  apellido: "Vaccari",
  edad: 33,
};

const { nombre, apellido, edad } = objeto;

console.log(nombre);
console.log(apellido);
console.log(edad);
```

> con esto podremos extraer los valores y guardarlos dentro de variables. Es primordial conocer el nombre de las variables.

## Spread Operator

El spread Operator es una estructura que permite destructurar un arreglo sacando su contenido.

```js
const animales = ["perro", "gato", "tortuga"];

console.log(...animales);

//resultado: 'perro' 'gato' 'tortuga'
```

## LocalStorage & SessionStorage

Dentro del navegador, tenemos la posibilidad de guardar temoporalmente algunos datos, para ello usaremos una API del navegador llamado `LocalStorage` `SessionStorage` estos datos se encuentran con un KEY : VALUE

### Guardado y recuperación de datos en localstorage y sessionstorage

```js
const object = {
  nombre: "Franco",
  apellido: "Vaccari",
  edad: 33,
};

localStorage.setItem("data", JSON.stringify(object)); //guarda un dato
const data = localStorage.getItem("data"); //obtiene datos
console.log(JSON.parse(data));
localStorage.removeItem("data"); //eloimina el objeto

//JSON.stringify transforma el objeto JS en un string JSON
//JSON.parse transforma un string JSON en un objeto de JavaScript
```
