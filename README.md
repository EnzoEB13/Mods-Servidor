```markdown
# Minecraft Updater - Electron


## Requisitos
- Node.js 18+ (recomendado)
- npm


## Instalar y ejecutar en modo desarrollo
1. `npm install`
2. `npm start`


## Construir instalador (Windows/Mac/Linux)
1. Ajusta `build` en package.json (appId, productName)
2. `npm run dist` (usa electron-builder para generar instaladores)


## Cómo publicar mods
- Usa GitHub Releases: crea un release y sube los .jar; en el manifest pon las URLs de descarga directas.
- Alternativas: Google Drive (link directo), Dropbox (link directo shared).


```


---


## Recomendaciones y notas importantes (breve)


1. **Hosting recomendado:** *GitHub Releases* es el mejor para versiones y descarga pública (permite links directos y control de versiones). Google Drive/Dropbox puede usarse, pero pueden necesitar generar "direct download links" y pueden tener límites de tráfico.


2. **Seguridad:** Ten cuidado al distribuir mods: algunos antivirus marcarán JARs desconocidos. Firma/valida los archivos con hashes (SHA-1/SHA-256) en el manifest para verificar integridad.


3. **Permisos y rutas:** En Windows la carpeta por defecto es `%appdata%/.minecraft`. En macOS `~/Library/Application Support/minecraft`. Permite que el usuario seleccione la carpeta.


4. **Mejoras posibles:** comparar hashes, soporte para mirror/CDN, descargas paralelas, reintentos, rollback, UI más rica.


5. **Visual Studio vs VS Code:** puedes usar **Visual Studio Code** (recomendado) para editar JS/Electron. El Visual Studio tradicional (Community) sirve para C#/C++ más que para Node.js; si tienes Visual Studio pero no VS Code, aún puedes usarlo para editar, pero la experiencia será mejor con VS Code.


---
