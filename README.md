# Supernova de Inestabilidad de Pares

Animación interactiva educativa de una **supernova de inestabilidad de pares** (Pair-Instability Supernova, PISn). Muestra la secuencia física completa: equilibrio de una estrella supermasiva, producción de pares electrón–positrón, colapso por pérdida de presión de radiación, fuga termonuclear, explosión total sin remanente y expansión del remanente nebular con su curva de luz.

## Características

- Secuencia completa en 6 fases con captions en español.
- HUD en tiempo real: temperatura del núcleo, presión de radiación, densidad de pares e⁻e⁺ y luminosidad.
- Sistemas de partículas para rayos γ, pares e⁻/e⁺, eyección y ⁵⁶Ni.
- Panel de curva de luz con comparación entre PISn, SN Ia y SN II.
- Controles: reproducir/pausar, reiniciar, velocidad y scrubber de timeline.
- Sin dependencias de build: Three.js se carga vía CDN con importmap.

## Requisitos

Solo un navegador moderno con soporte para WebGL2. No requiere Node.js ni Python, aunque para el desarrollo local se recomienda servir los archivos por HTTP por el uso de módulos ES.

## Cómo ejecutar localmente

Desde la carpeta `exposicion/`:

```bash
python -m http.server 8080
```

O si prefieres Node:

```bash
npx serve .
```

Luego abre: http://localhost:8080

## Despliegue futuro en GitHub Pages

1. Crear un repositorio nuevo en GitHub (por ejemplo `pair-instability-supernova`).
2. Inicializar git dentro de esta carpeta y hacer push a la rama `main`:

```bash
git init
git add .
git commit -m "Initial PISn animation"
git remote add origin https://github.com/<tu-usuario>/pair-instability-supernova.git
git push -u origin main
```

3. En GitHub: **Settings → Pages → Source: Deploy from a branch → main / root**.
4. La animación estará disponible en `https://<tu-usuario>.github.io/pair-instability-supernova/`.

## Estructura

```
exposicion/
├── index.html
├── css/style.css
├── js/
│   ├── main.js
│   ├── phases.js
│   ├── star.js
│   ├── particles.js
│   ├── explosion.js
│   ├── lightcurve.js
│   ├── hud.js
│   └── captions.js
└── README.md
```

## Créditos y referencia

Contenido físico basado en la entrada de Wikipedia *Pair-instability supernova* y en modelos estelares de estrellas supermasivas de baja metalicidad.
