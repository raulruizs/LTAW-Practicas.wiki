# Enlace a la práctica 1:https://github.com/raulruizs/LTAW-Practicas/tree/main/P1
# Documentación técnica
### Servidor Web
El servidor web lo he implementado utilizando nodejs. En la práctica nos dice que se debe llamar tienda.js. Con él, gestiono el servidor web de mi página creada, una tienda de suplementación deportiva. 

Es capaz de servir recursos como imágenes, css, javascript y otros ficheros.
Nuestro servidor estará escuchando en el puerto **8001** como nos indica las especificaciones.
El servidor es capaz de servir correctamente archivos html, css, javascript e imágenes. 

En caso de solicitarse algún recurso no disponible, nuestro servidor genera una página html de error, a la que hemos llamado 404.html
### Front-end
Para mi práctica, he decidido crear una tienda de suplementación deportiva online, que consta de 3 productos principales, 'NodeLift', en honor a nodejs con el que estamos trabajando. 

Trabajo con un index.html en el que se forma esta página web y un index.css en el que le doy forma a la página y estilo. Para cada producto he creado un .html junto con una hoja de estilo común a los 3 productos a la que he llamado productos.css

Cuando nos posicionamos encima de cada producto y hacemos click con el botón izquierdo, nos lleva a otra página con la descripción del producto y su precio.

# 📖 Manual de usuario
**1º)** Tener descargados todos los archivos y extensiones necesarios para trabajar desde vscode, en mi caso he necesitado instalado nodejs en mi pc. Todas las especificaciones y ayudas necesarias las he encontrado principalmente en los archivos de la asignatura S2 y S3.

**2º)** Abrir un terminal en vscode y escribir node -v para confirmar que tienes instalado el archivo y empezar a utilizar nodejs; Te debe salir la versión, en mi caso la v22.14.0

**3º)** Escribir en la terminal: node tienda.js, con el que dejamos funcionando el puerto 8001 en mi caso.

**4º)** En un buscador de Google como Chrome, ponemos localhost:8001 ya que estamos trabajando en el mismo ordenador, o si queremos acceder desde el teléfono móvil debemos poner la dirección IP de la siguiente forma: http://192.168.1.41:8001 en mi caso (pondré una captura de mi movil para verificar que funciona)

<img src="https://raw.githubusercontent.com/raulruizs/LTAW-Practicas/main/P1/L3/imagenes/NodeLift.jpg" width="300" height="650">



**5º)** Ya puedes navegar por la tienda pinchando en los 3 productos y elegir el que más te guste. Si pulsas el botón de retorno a tienda, volverás a la página principal.

# Mejoras
He creado un archivo de estilo .css para cada producto, dando más claridad a cada uno y con sus respectivas especificaciones de producto.

He añadido una pequeña mejora en el estilo de mi pagina principal para que cuando te posiciones sobre ella haga un pequeño zoom (muy típico en tiendas online)

He añadido también un fondo para mi página principal .
