# Tarea 9 · Laboratorio de eventos

**Autor:** Fernando José García Fernández · Desarrollo Web en Entorno Cliente (DWEC) · 2.º DAW · Curso 2026-27

En esta práctica he completado seis ejercicios sobre eventos de JavaScript. He comparado varias formas de escuchar eventos, trabajado con el teclado, la captura y el burbujeo, y usado delegación para manejar una lista. También he comprobado datos con expresiones regulares y guardado preferencias en cookies. Para abrirla, ejecuto Live Server desde VS Code y puedo ver los mensajes de la consola con F12.

## Capturas

### a) La página recién cargada

<img src="capturas/a-pagina.png" alt="La página recién cargada con mi nombre y los seis ejercicios" width="600">

Se ve mi nombre, las seis tarjetas de ejercicios y el estado inicial de las preferencias.

### b) Ejercicios 1 y 2: eventos y teclado

<img src="capturas/b-ej1-ej2.png" alt="Registro de eventos y teclas pulsadas" width="600">

Al pulsar el botón de `.onclick` solo queda activo el segundo manejador; `addEventListener` ejecuta los dos. La captura muestra también el registro de los cuatro botones y `e.key` y `e.code` al pulsar una tecla con Mayús. En el campo postal se ve el aviso cuando intento escribir una letra.

### c) Ejercicios 3 y 4: captura, burbujeo y delegación

<img src="capturas/c-ej3-ej4.png" alt="Recorrido del clic y lista de ideas" width="600">

Al pulsar en «interior», la captura pasa de «exterior» a «medio» y luego a «interior»; el burbujeo vuelve desde «interior» por «medio» hacia «exterior». Con el interruptor activo, `stopPropagation()` en «medio» impide que el evento llegue a «exterior». `target` es la caja pulsada y `currentTarget` es la caja cuyo manejador se está ejecutando. La lista permite añadir ideas, tacharlas y borrarlas con un único manejador.

### d) Ejercicio 5: expresiones regulares

<img src="capturas/d-ej5-regex.png" alt="Comprobación de formatos y teléfonos ocultos" width="600">

Se ven los formatos comprobados y los teléfonos reemplazados por asteriscos. La bandera `g` hace que `match()` encuentre todos los teléfonos (y devuelve `null` si no encuentra ninguno) y que `replace()` los oculte todos; sin `g`, solo se obtiene o sustituye la primera coincidencia.

### e) Ejercicio 6: preferencias en cookies

<img src="capturas/e-ej6-cookies.png" alt="Preferencias guardadas en cookies y tema oscuro" width="600">

Después de guardar mi nombre y seleccionar el tema oscuro, recargo la página y se recuperan las preferencias. Las cookies usan `max-age` para durar treinta días, `path=/` para estar disponibles en la ruta y `SameSite=Lax`; el botón permite borrarlas.

## Reflexión

El burbujeo permite que un evento suba desde el elemento pulsado hasta sus contenedores. Por eso puedo poner un solo manejador en la lista y atender también las ideas que añado después. `target` indica dónde empezó el clic y `currentTarget` qué elemento está ejecutando el manejador. Las expresiones regulares ayudan a comprobar formatos en el navegador, pero esas comprobaciones se pueden saltar, así que un servidor también tendría que validar los datos. En cookies guardaría preferencias sencillas, como el tema y el nombre de saludo. No guardaría contraseñas ni información privada en ellas.

## Fuentes

- [Eventos — JavaScript, MDN](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Event)
- [Expresiones regulares — JavaScript, MDN](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Regular_expressions)
- [Cookies, document.cookie — MDN](https://developer.mozilla.org/es/docs/Web/API/Document/cookie)
- [Bootstrap 5.3](https://getbootstrap.com/docs/5.3/)
- [Regex101](https://regex101.com/), para probar expresiones regulares.

## Uso de IA

He usado ChatGPT y Claude para aclarar dudas y proponer ideas para algunas funciones. He revisado el código y adaptado las propuestas a los ejercicios. También he consultado MDN, Bootstrap y Regex101.
