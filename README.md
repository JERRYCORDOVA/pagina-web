# Página Web (HTML, CSS y JavaScript)

Descripción
- Proyecto simple de una página web construida con HTML, CSS y JavaScript. Ideal como base para una landing page, portafolio o práctica de frontend.

Tecnologías
- HTML5
- CSS3 (Flexbox / Grid)
- JavaScript (vanilla)
- Opcional: Live Server, Python HTTP server, GitHub Pages para despliegue

Estructura recomendada de archivos
- index.html — Punto de entrada de la página
- css/
  - style.css — Estilos principales
- js/
  - main.js — Lógica y comportamiento
- assets/
  - images/ — Imágenes y recursos estáticos
  - fonts/ — Fuentes locales (opcional)

Ejemplo rápido de archivos
- index.html

```
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mi Página</title>
  <link rel="stylesheet" href="css/style.css" />
</head>
<body>
  <header>
    <h1>Bienvenido</h1>
  </header>
  <main id="app">
    <p>Contenido de ejemplo.</p>
    <button id="btn">Haz clic</button>
  </main>
  <script src="js/main.js"></script>
</body>
</html>
```

- css/style.css

```
:root{
  --bg:#f7f7f7;
  --accent:#1e88e5;
  --text:#222;
}
*{box-sizing:border-box}
body{
  margin:0;
  font-family:system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;
  background:var(--bg);
  color:var(--text);
  display:flex;
  min-height:100vh;
  align-items:center;
  justify-content:center;
}
header{margin-bottom:1rem}
button{
  background:var(--accent);
  color:#fff;
  border:none;
  padding:.6rem 1rem;
  border-radius:6px;
  cursor:pointer;
}
button:hover{opacity:.95}
```

- js/main.js

```
document.addEventListener('DOMContentLoaded', () => {
  const btn = document.getElementById('btn');
  if (btn) {
    btn.addEventListener('click', () => {
      alert('¡Has hecho clic!');
    });
  }
});
```

Cómo ejecutar localmente
1. Clona el repositorio:
   - git clone https://github.com/JERRYCORDOVA/pagina-web.git
2. Abre index.html en tu navegador (doble clic) o sirve el proyecto con un servidor local:
   - Con Python 3: python -m http.server 8000
   - Con Live Server (VSCode): clic derecho en index.html → "Open with Live Server"
   - Con npm (opcional): instala un paquete como `lite-server` y añade un script "start" en package.json

Despliegue
- GitHub Pages: en tu repositorio ve a Settings → Pages y elige la rama (por ejemplo main) y la carpeta / (root) para publicar.
- Otras opciones: Netlify, Vercel, surge.sh

Buenas prácticas
- Mantén HTML semántico y accesible (atributos alt, roles cuando apliquen).
- Separa estilos y scripts en archivos externos.
- Usa herramientas de linting y formateo (Prettier, ESLint) si el proyecto escala.

Contribuir
- Crea un fork o rama, realiza cambios y abre un pull request.
- Describe cambios en el PR y añade capturas o pasos para reproducir si aplica.

Licencia
- Añade una licencia apropiada (por ejemplo MIT) en LICENSE si deseas permitir el uso abierto del proyecto.

Contacto
- Autor: JERRYCORDOVA
- Si quieres que adapte este README a otro idioma, añadir pasos para CI/CD, o generar un template de proyecto con npm + bundler (Vite/Parcel), dímelo y lo preparo.