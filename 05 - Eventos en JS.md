# Eventos

Los eventos permiten disparar un código cuando suceda algo en particular como por ejemplo, un clic, la perdida del foco, el paso del puntero del mouse, etc.

Para manejar estos eventos JS lo hace a través de métodos muy sencillos de usar y con una estructura.

```js
const btn = document.getElementById("btn");

btn.addEventListener("click", () => {
  console.log("Clic en el boton");
});
```

Empleamos el método `addEventListener(event, callback)`
este debe ser incluido a un elemento seleccionado y estará escuchando los eventos, cuando el evento coincida con el que detallamos en el primer parámetro, se disparará el callback.

### Lista de eventos

#### Eventos de mouse

- click
- dblclick
- mouseover
- mouseout
- contextmenu (clic derecho)
- mouseenter
- mouseleave
- mouseup
- mousemove
- mousedown

#### Eventos de teclado

- keypress
- keydown
- keyup

#### Eventos de la interfaz

- error
- load
- beforeunload
- unload
- resize
- scroll
- select

## Timers

Un timer o temporizador sirve para lanzar un evento una vez que pase un período de tiempo, esto es útil para por ejemplo hacer desaparecer un cartel de la pantalla.

```js
const cartel = document.getElementById("cartel");

setTimeout(() => {
  cartel.classList.toggle("show");
}, 2000);
//El cartel desaparece a los 2 segundos
```
