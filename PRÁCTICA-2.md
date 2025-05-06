# Enlace a la práctica 2:** [https://github.com/raulruizs/LTAW-Practicas/tree/main/P2](https://github.com/raulruizs/LTAW-Practicas/tree/main/P2)

# Documentación técnica

### Servidor Web
El servidor web lo he implementado utilizando **Node.js**. En la práctica nos dice que debe llamarse `tiendafinal.js`. Con él, gestiono el servidor web de mi tienda online de suplementación deportiva.

Es capaz de servir recursos como imágenes, CSS, JavaScript y otros ficheros. Nuestro servidor está escuchando en el puerto **8001**, como se especifica en el enunciado. Además, maneja rutas dinámicas como `/login`, `/anadir-carrito` o `/finalizar-compra`, y usa cookies para gestionar sesión y carrito.

### Base de datos (fichero `tienda.json`)
He añadido un archivo `tienda.json` como base de datos, que contiene:
- **Usuarios**: Nombre de usuario, nombre real y correo electrónico. Incluye al menos dos usuarios (uno root).
- **Productos**: Cada producto tiene nombre, descripción, precio y stock.
- **Pedidos**: Se guardan los pedidos realizados, incluyendo usuario, dirección, tarjeta y productos.

### Front-end
La página principal (`index.html`) muestra los productos de forma visual, permitiendo añadirlos al carrito. Cada producto tiene su propia página con descripción y botón para añadirlo.

También he implementado:
- **`carrito.html`**: Muestra los productos añadidos.
- **`login.html`**: Permite iniciar sesión con un nombre de usuario.
- **`finalizar_compra.html`**: Formulario para completar el pedido.

El **stock se representa visualmente** y se reduce al añadir al carrito, aunque **no se modifica en el JSON**, solo de forma visual con `localStorage`.

# Manual de usuario

1º) Tener descargados todos los archivos y tener instalado Node.js en el sistema.  
Puedes verificarlo con el comando `node -v`. En mi caso, tengo la versión `v22.14.0`.

2º) Abrir un terminal en VSCode y ejecutar el servidor con:

```bash
node tiendafinal.js

# Mejoras
- Control de stock visual en el navegador, usando localStorage, sin alterar el JSON.

- Carrito persistente mediante cookies.

- Formulario de compra con resumen visual del pedido antes de confirmar.

- Login funcional que almacena el usuario y muestra que estás registrado.

- Interfaz mejorada con estilos personalizados y más visual.