# Subidor a GitHub

Página: https://ohm-aster.github.io/subidor/ · Datos: https://github.com/Ohm-Aster/subidor-datos (privado)

Página estática (GitHub Pages) para subir archivos o carpetas desde el navegador a un repositorio, y descargar lo que Claude deje en `resultados/`.

## Cómo funciona

- **Repo de la página** (puede ser público): solo contiene `index.html`. Se publica con GitHub Pages.
- **Repo de datos** (recomendado privado): ahí caen tus archivos en `entrada/<fecha-hora>/` y Claude deja lo que genere en `resultados/`.

La página habla directo con la API de GitHub usando un token personal que vive solo en tu navegador. Cada subida es **un solo commit**, aunque sean muchos archivos.

## Configuración (una vez)

1. **Crea el repo de datos**, por ejemplo `subidor-datos`, como **privado** y con un README (no puede estar vacío).
2. **Crea un token fine-grained**: GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.
   - Repository access: *Only select repositories* → `subidor-datos`.
   - Permissions → Repository → **Contents: Read and write** (Metadata: Read se agrega solo).
   - Ponle fecha de expiración.
3. **Crea el repo de la página**, por ejemplo `subidor` (ya creado).
4. En ese repo: Settings → Pages → Source: *Deploy from a branch* → `main` / `root`. En un minuto queda en `https://ohm-aster.github.io/subidor/`.
5. Abre la página, llena usuario, repo de datos y token, y presiona **Probar conexión**.

## Darle acceso a Claude

En claude.ai conecta GitHub (Settings → Connectors) y autoriza el repo de datos. Luego, en un chat, pídele algo como:

> Revisa `entrada/2026-12-08_163000` en `Ohm-Aster/subidor-datos`, sigue `_instrucciones.md` y deja el resultado en `resultados/`.

Claude clona el repo, procesa los archivos y hace push a `resultados/`. Tú los descargas desde la sección 3 de la página.

## Límites y seguridad

- Máximo ~95 MB por archivo (límite de la API). Para lotes muy grandes, divide la subida.
- Si el repo de la página y el de datos son el mismo y es público, **todo lo que subas será público**. Por eso conviene separarlos.
- GitHub Pages en un repo privado requiere plan de pago; con el esquema de dos repos no lo necesitas.
- El token nunca se guarda en el repo. Usa "Olvidar token" en equipos compartidos.
