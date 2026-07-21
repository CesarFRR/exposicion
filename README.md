# Animaciones de muerte estelar

Animaciones interactivas educativas sobre la muerte de las estrellas, con la misma UI y estructura.

## 1. Supernova de Inestabilidad de Pares (`index.html`)

Muestra la secuencia física completa: equilibrio de una estrella supermasiva (130–250 M☉), producción de pares electrón–positrón, colapso por pérdida de presión de radiación, fuga termonuclear, explosión total sin remanente y expansión del remanente nebular con su curva de luz.

## 2. De Gigante Roja a Enana Blanca (`enana-blanca.html`)

Muerte tranquila de una estrella como el Sol (<8 M☉). **No es una supernova**: secuencia principal → gigante roja → flash de helio → rama asintótica gigante (AGB) → nebulosa planetaria → enana blanca que se enfría. Incluye el track de luminosidad vs edad (log-log) con la curva de enfriamiento tipo Mestel.

## 3. Supernova que deja un Agujero Negro (`agujero-negro.html`)

Supernova de colapso de núcleo de una estrella >25–40 M☉: supergigante roja → estructura de cebolla (H, He, C, Ne/O, Si, Fe) → colapso del núcleo de hierro con ráfaga de ~10⁵⁸ neutrinos → explosión con fallback → formación del agujero negro → disco de acreción con jets relativistas.

**Trucos visuales de la comunidad usados (sin raytracing):**
- **Falso lensing**: shader de post-procesamiento 2D de distorsión radial (1 operación por píxel) que imita el anillo de Einstein.
- **Disco doblado por geometría**: semianillo trasero con vértices elevados (vertex trick) para el look de Interstellar.
- **Doppler beaming**: un lado del disco brilla más, como en la física real.
- Curva de luz: hipernova tipo colapsar (SN 1998bw) vs SN II-P vs supernova fallida.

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
├── index.html            # Supernova de inestabilidad de pares
├── enana-blanca.html     # Gigante roja → nebulosa planetaria → enana blanca
├── agujero-negro.html    # Colapso de núcleo → agujero negro + disco
├── css/style.css         # UI compartida
├── js/                   # Módulos de la animación PISn
│   ├── main.js ... captions.js
│   ├── wb/               # Módulos de la animación enana blanca
│   │   └── main-wb.js ... captions-wb.js
│   └── bh/               # Módulos de la animación agujero negro
│       ├── main-bh.js
│       ├── blackhole.js  # horizonte, anillo de fotones, disco doblado, jets
│       ├── lensing.js    # falso lensing (shader de distorsión radial 2D)
│       ├── star-bh.js    # supergigante + capas de cebolla
│       ├── particles-bh.js # neutrinos, eyección, fallback, acreción
│       ├── lightcurve-bh.js
│       ├── hud-bh.js
│       ├── phases-bh.js
│       └── captions-bh.js
└── README.md
```

## Créditos y referencia

Contenido físico basado en la entrada de Wikipedia *Pair-instability supernova* y en modelos estelares de estrellas supermasivas de baja metalicidad.
