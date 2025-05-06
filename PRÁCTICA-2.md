# Enlace a la práctica 1:https://github.com/raulruizs/LTAW-Practicas/tree/main/P2
# Documentación técnica
### Base de datos en fichero JSON
El servidor web lo he desarrollado en Node.js y se llama tiendafinal.js. Este archivo gestiona las peticiones HTTP y permite servir archivos HTML, CSS, imágenes y JavaScript.
El servidor escucha en el puerto 8001, tal y como se exige en el enunciado, y responde correctamente a peticiones de recursos estáticos y rutas dinámicas como /login, /anadir-carrito y /finalizar-compra.

Además, implementa una lógica de cookies para mantener sesiones, carrito de la compra, y gestión de usuarios registrados.
Base de datos (tienda.json)
He incluido una base de datos local en formato JSON donde almaceno tres estructuras:

Usuarios: Contiene al menos dos usuarios: root y uno normal, con su nombre, nombre real y correo.

Productos: Cada producto incluye nombre, descripción, precio y stock.

Pedidos: Al finalizar una compra, se almacena un nuevo pedido con los siguientes datos: nombre de usuario, dirección de envío, tarjeta y productos comprados.

Rutas dinámicas implementadas
/login: Procesa el inicio de sesión y guarda al usuario en una cookie.

/anadir-carrito: Añade productos al carrito si hay stock, sin modificar la base de datos.

/finalizar-compra: Recoge dirección y tarjeta y guarda el pedido en tienda.json.

Front-end
La tienda cuenta con una página principal (index.html) en la que aparecen los tres productos disponibles.
Cada producto tiene su propia página HTML con más información y un botón para añadirlo al carrito.

Se han creado también:

carrito.html: Página que muestra el contenido actual del carrito usando cookies.

login.html: Página de inicio de sesión.

finalizar_compra.html: Formulario de dirección y tarjeta. Al confirmar, se guarda el pedido y se muestra un mensaje de éxito.

El stock de los productos se representa visualmente y se reduce al añadir al carrito, pero no se modifica en el fichero JSON, manteniendo la base de datos limpia.

Manual de usuario
Asegúrate de tener Node.js instalado. Puedes verificarlo con node -v.

Coloca todos los archivos del proyecto en la misma carpeta.

Ejecuta node tiendafinal.js en la terminal para iniciar el servidor en localhost:8001.

Abre tu navegador y accede a http://localhost:8001.

Haz clic en "🔐 Iniciar sesión" e introduce un nombre de usuario válido (como root).

Navega por la tienda y añade productos al carrito.

Haz clic en "🛒 Ver carrito" para ver lo que llevas.

Al pulsar "✅ Finalizar compra", introduce dirección y tarjeta para realizar la compra.

Aparecerá un mensaje de confirmación, y tu pedido quedará registrado en tienda.json.

Mejoras implementadas
Control de stock visual en la interfaz, almacenado en localStorage para cada sesión.

El stock se muestra dinámicamente y se actualiza al añadir al carrito.

Implementación de carrito de la compra usando cookies.

Sistema de login básico usando nombre de usuario y cookies de sesión.

Formulario de compra funcional que guarda los pedidos reales con todos los datos.

