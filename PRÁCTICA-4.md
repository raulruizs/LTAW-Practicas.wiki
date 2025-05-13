# Enlace a la práctica 3:**[https://github.com/raulruizs/LTAW-Practicas/tree/main/P4](https://github.com/raulruizs/LTAW-Practicas/tree/main/P4)**

# Documentación técnica

## Proceso principal (`main.js`)
- Desarrollado en **Electron**, lanza una ventana con interfaz HTML.
- Llama a `startServer()` para iniciar el servidor Node.js (como en la práctica 3).
- Envía al renderer información del sistema:
  - Versión de Node, Electron y Chrome.
  - IP local y URL para conectar al chat.
- Escucha mensajes desde la interfaz para reenviar a todos los clientes.
- Escucha el evento `mensaje-prueba` y reenvía a todos por socket.io.

## Servidor (`server.js`)
- Basado en Express y Socket.IO.
- Escucha en el puerto **8080**.
- Sirve archivos estáticos y el `index.html`.
- Gestiona eventos de socket:
  - Mensaje normal, comandos `/help`, `/list`, `/hello`, `/date`.
  - Indicador "escribiendo" (evento `typing`).
  - Desconexión y actualización del contador de usuarios.
- Informa al proceso principal del número de usuarios y mensajes entrantes.

## Interfaz gráfica (`index.html`, `style.css`, `client.js`)
- HTML adaptado con CSS en color azul y centrado.
- `client.js` gestiona:
  - Entrada de mensajes (Enter o botón tienes las dos opciones).
  - Indicador "escribiendo...".
  - Almacenamiento del usuario con `localStorage`.
  - Sonido de notificación al recibir mensajes.
  - Diferencia visual de mensajes propios y de otros usuarios.
- Muestra información técnica en una caja lateral:
  - IP local, versiones de entorno, número de usuarios...


# 📖 Manual de usuario

## Requisitos previos
- Tener instalado **Node.js** y **Electron** (se instala por npm).
- Haber clonado el repositorio.

## Instalación y ejecución

cd ruta/a/LTAW-Practicas/P4/Electron

npm install

npm start