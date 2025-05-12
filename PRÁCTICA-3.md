# Enlace a la práctica 3
**[https://github.com/raulruizs/LTAW-Practicas/tree/main/P3](https://github.com/raulruizs/LTAW-Practicas/tree/main/P3)**

---

# Documentación técnica

## Estructura del proyecto
\`\`\`plaintext
P3/
├── public/
│   ├── index.html      # Interfaz web del chat
│   ├── style.css       # Estilos de la aplicación
│   ├── client.js       # Lógica cliente (Socket.IO)
│   └── notificacion.mp3# Sonido al recibir mensajes
├── server.js           # Lógica servidor (Express + Socket.IO)
├── package.json        # Dependencias y scripts
└── package-lock.json   # Bloqueo de versiones
\`\`\`

## Servidor (\`server.js\`)
- Implementado en **Node.js** usando los paquetes **express** y **socket.io**.
- Escucha en el puerto **8080**.
- Sirve los recursos estáticos de la carpeta \`public/\`.
- Gestiona conexiones de clientes:
  1. Al conectar, emite un mensaje de bienvenida solo al cliente nuevo.
  2. Re-emite a todos el aviso de "nuevo usuario conectado".
  3. Procesa mensajes que comienzan con \`/\` como comandos:
     - \`/help\`: lista de comandos disponibles.
     - \`/list\`: número de usuarios conectados.
     - \`/hello\`: saludo del servidor.
     - \`/date\`: fecha y hora actuales.
  4. Reenvía al resto los mensajes normales.
- Añadida funcionalidad de **typing**:
  - Escucha evento \`typing\` del cliente.
  - Propaga a todos (menos emisor) quién está escribiendo.

## Cliente (\`public/client.js\`)
- Se conecta al servidor con \`io()\`.
- Almacena el **nickname** en \`localStorage\` tras iniciar sesión.
- Emite:
  - \`message\` al enviar texto.
  - \`typing\` en cada pulsación y al dejar de escribir.
- Escucha:
  - \`message\`: muestra el mensaje en pantalla y reproduce un sonido de notificación.
  - \`typing\`: actualiza el indicador "X está escribiendo…".

## Recursos estáticos (\`public/\`)
- **index.html**: contiene el formulario de login, área de mensajes, indicador typing y campo de entrada.
- **style.css**: diseño responsivo, chat centrado, burbujas de mensaje, overlay de login.
- **notificacion.mp3**: efecto de sonido al recibir un mensaje.

---

# Manual de usuario

## Requisitos previos
- Tener instalado **Node.js** (v18+ recomendado).
- Contar con el repositorio clonado en local.

## Instalación y arranque
1. Abrir terminal en la carpeta \`P3/\`:
   \`\`\`bash
   cd ruta/a/LTAW-Practicas/P3
   \`\`\`
2. Instalar dependencias:
   \`\`\`bash
   npm install
   \`\`\`
3. Iniciar el servidor:
   \`\`\`bash
   npm start
   # ó directamente: node server.js
   \`\`\`
4. Abrir el navegador en:
   \`\`\`
   http://localhost:8080
   \`\`\`

## Uso del chat
1. En la pantalla principal, **introduce tu nickname** y pulsa "Iniciar Sesión".
2. El chat se muestra con:
   - Área de mensajes.
   - Indicador "X está escribiendo…".
   - Campo de texto para enviar.
3. Escribe tu mensaje y pulsa **Enter** o escribe y espera el evento de cambio.
4. Al recibir mensajes de otros, escucharás un **sonido de notificación**.
5. Prueba comandos especiales (solo los ve quien los envía):
   - \`/help\` → lista de comandos.
   - \`/list\` → número de usuarios.
   - \`/hello\` → saludo del servidor.
   - \`/date\` → fecha y hora.

---

# Mejoras implementadas

- 🎵 **Notificaciones sonoras** al recibir mensajes.
- 🆔 **Nicknames** persistentes mediante \`localStorage\`.
- ⌨️ **Indicador "X está escribiendo…"** en tiempo real.