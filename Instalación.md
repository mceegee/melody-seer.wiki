# Instalación y Primeros pasos

## Requisitos

- Tener instalado Java (JRE)
- Tener yt-dlp disponible en el sistema (Preferiblemente tenerlo en la carpeta del usuario). [Puedes descargarlo desde aquí.](https://github.com/yt-dlp/yt-dlp)
- Conexión a internet para la nube y descargas
- Cuenta para acceder a los recursos de la nube
- **Credenciales de prueba:**  
  - Usuario de ejemplo: `a@b.c`  
  - Contraseña de ejemplo: `string`  
- Sistema operativo compatible: Windows, macOS o Linux.

## Acceso a la aplicación

### 1. Clonar el repositorio

Clona el proyecto en tu ordenador:
- git clone https://github.com/mceegee/melody-seer

![2026-03-0817-11-24-ezgif com-crop](https://github.com/user-attachments/assets/f436973d-a345-4ff6-9318-e5c9858a2498)

### 2. Ejecuta la app
1. Abre **Apache NetBeans**.
2. En el menú superior selecciona **File → Open Project**.
3. Busca la carpeta del proyecto que has clonado o descomprimido.
4. Selecciona el proyecto **melody-seer** y pulsa **Open Project**.
5. Una vez cargado el proyecto, pulsa el botón **Run (▶)** en la barra superior o presiona **F6** para ejecutar la aplicación.

![2026-03-0817-19-11-ezgif com-crop](https://github.com/user-attachments/assets/e400ce07-a0f1-4270-895c-beecabf1c818)

### 3. Inicia sesión con la cuenta
- Escribe tu correo en el campo **Username**.

- Escribe tu contraseña en el campo **Password**.

- Si quieres mantener la sesión iniciada, marca la casilla **Remember username and password**.

- Pulsa el botón **Log In**.

![2026-03-0816-48-49-ezgif com-crop](https://github.com/user-attachments/assets/95ced81e-c555-438b-a5f0-01243ba1a3d0)

### 4. Configurar carpetas y yt-dlp

Para poder descargar vídeos correctamente es necesario configurar **yt-dlp** y la carpeta donde se guardarán los archivos.
Por defecto, la aplicación utilizará el archivo yt-dlp.exe que se encuentre en la carpeta del usuario y guardará los archivos temporales dentro de AppData\Roaming.

- En la barra superior abre el menú **Edit**.
- Selecciona la opción **Preferences**.

Se abrirá la ventana de configuración.

![ezgif com-animated-gif-maker](https://github.com/user-attachments/assets/464cf15a-e67f-446a-a972-0bdedca076d9)

### Opciones disponibles

- **Select yt-dlp path**  
  Permite seleccionar la ruta donde se encuentra el archivo **yt-dlp.exe**, que es la herramienta utilizada por la aplicación para descargar vídeos desde YouTube.

- **Path to store temporary files**  
  Permite elegir la carpeta donde se guardarán los archivos temporales durante el proceso de descarga.

- **Limit download to**  
  Permite configurar la **velocidad máxima de descarga**.  
  Si se selecciona **Don't limit**, la descarga utilizará toda la velocidad disponible de la conexión.

Después de configurar estas opciones, la aplicación estará lista para descargar vídeos y audio.

---
