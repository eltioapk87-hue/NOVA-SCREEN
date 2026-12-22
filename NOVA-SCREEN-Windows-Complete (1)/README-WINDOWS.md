# NOVA SCREEN — Empaquetado e instalación para Windows

## ¿Por qué antes aparecía un error de NPX en Windows?
Los scripts anteriores (`Abrir-NOVA-SCREEN.bat` y `build-windows.bat`) llamaban al comando `npx`. Si Windows no tiene Node.js instalado en el PATH o si ejecutas el `.bat` desde dentro del ZIP sin descomprimirlo primero, Windows intenta resolver `npx` y falla con un error de extracción o ejecución.

En esta versión **se eliminó `npx` por completo** de todos los scripts, configuraciones y workflows, y se añadió el icono oficial real en formato **Windows `.ico` multirresolución** (`16, 32, 48, 64, 128, 256 px`) y **`.png` (`512×512`)**.

---

## Cómo obtener el instalador independiente `NOVA SCREEN Setup.exe`
El archivo final **`NOVA SCREEN Setup.exe`** generado por Electron Builder incluye Chromium, Electron y todas las dependencias dentro del propio instalador: **en el equipo final NO hace falta instalar Node.js ni ejecutar comandos.**

### Opción 1 — Automática en la nube (sin instalar Node.js en tu PC)
1. Descomprime **`NOVA-SCREEN-Windows-Complete.zip`** y sube el contenido a un repositorio en GitHub.
2. En GitHub, abre la pestaña **Actions** → selecciona **`Build Windows Installer (NOVA SCREEN Setup.exe)`** → pulsa **Run workflow**.
3. Al finalizar (en un servidor real `windows-latest`), descarga el archivo **`NOVA-SCREEN-Windows-Setup-EXE`** que contiene **`NOVA SCREEN Setup.exe`**.

### Opción 2 — Compilar una sola vez en Windows
1. Haz clic derecho en **`NOVA-SCREEN-Windows-Complete.zip`** → **Extraer todo**.
2. Asegúrate de tener **Node.js 20+** instalado (https://nodejs.org) únicamente para compilar el instalador.
3. Haz doble clic en **`build-windows.bat`** (usa `node_modules\.bin\electron-builder.cmd` directamente, sin `npx`).
4. Al terminar se abrirá la carpeta **`release\`** con **`NOVA SCREEN Setup.exe`**, listo para instalar y compartir en cualquier Windows sin Node.js.

---

## Cómo usar la captura real de ventanas y navegador
1. Instala y abre **NOVA SCREEN**.
2. Si tu navegador (Chrome, Edge, Firefox) aún no está abierto, pulsa **Abrir navegador** en la barra superior o dentro del selector de fuentes.
3. Asegúrate de que la ventana del navegador **no esté minimizada** en la barra de tareas.
4. Pulsa **REC** → elige la pestaña **Ventanas** (o **Pantallas** para toda la pantalla) → selecciona la ventana deseada.
5. Usa **Pausar**, **Continuar** y **Detener** desde la barra flotante. Los videos se guardan automáticamente en `Videos\NOVA SCREEN`.
