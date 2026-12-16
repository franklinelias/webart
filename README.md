# Navidad AR 4.0 — Departamento de Sistemas

Proyecto web de realidad aumentada con MindAR + A-Frame para reconocer cinco imágenes y mostrar cinco modelos GLB diferentes, con movimiento, mensajes y voz sintética en español.

## 1. Estructura

```text
navidad-ar-4/
├── index.html
├── marcadores.mind              # Debes generarlo con tus 5 imágenes
├── modelos/
│   ├── santa.glb                # Tus modelos 3D
│   ├── reno.glb
│   ├── arbol.glb
│   ├── regalo.glb
│   └── muneco.glb
├── marcadores/
│   └── README.txt               # Guarda aquí las imágenes originales si deseas
└── audios/
    └── README.txt               # Reservado para futuros audios
```

## 2. Coloca tus modelos GLB

Copia tus cinco modelos a `modelos/` y nómbralos exactamente así:

- `santa.glb`
- `reno.glb`
- `arbol.glb`
- `regalo.glb`
- `muneco.glb`

Si tus archivos tienen otros nombres, puedes renombrarlos o cambiar las rutas `src` de los cinco `<a-asset-item>` en `index.html`.

**Importante:** el proyecto incluye movimientos sencillos creados desde A-Frame (flotar, girar o pulsar). No son animaciones de esqueleto ni movimientos de brazos. Para que Santa salude con el brazo, el GLB debe incluir una animación de saludo y habría que añadir un reproductor de animaciones compatible.

## 3. Genera el archivo marcadores.mind

1. Prepara cinco imágenes impresas que se usarán como marcadores.
2. Abre el compilador oficial de MindAR: https://hiukim.github.io/mind-ar-js-doc/tools/compile/
3. Carga las cinco imágenes en el orden que deseas.
4. Compila y descarga el archivo `.mind`.
5. Renómbralo exactamente `marcadores.mind`.
6. Colócalo en la raíz del proyecto, junto a `index.html`.

El orden es fundamental:

| Orden al compilar | targetIndex | Modelo |
|---|---:|---|
| Imagen 1 | 0 | santa.glb |
| Imagen 2 | 1 | reno.glb |
| Imagen 3 | 2 | arbol.glb |
| Imagen 4 | 3 | regalo.glb |
| Imagen 5 | 4 | muneco.glb |

Si cambias el orden de las imágenes en el compilador, debes ajustar también los `targetIndex` de `index.html`.

Consejo: usa imágenes con muchos detalles, buen contraste y rasgos visuales distribuidos. No uses cinco imágenes casi idénticas. Imprime los marcadores con buena calidad y prueba el reconocimiento antes del concurso.

## 4. Prueba local

La cámara del navegador requiere un contexto seguro (HTTPS o localhost). No abras `index.html` directamente con doble clic.

Con Python instalado, desde la carpeta del proyecto ejecuta:

```bash
python -m http.server 8000
```

Luego abre `http://localhost:8000` en el navegador para revisar la carga de archivos. Para probar cámara en un celular, publica el proyecto en HTTPS (por ejemplo, GitHub Pages).

## 5. Publicar en GitHub Pages

1. Crea un repositorio público, por ejemplo `navidad-ar`.
2. Sube `index.html`, `marcadores.mind` y las carpetas `modelos/`, `marcadores/` y `audios/`.
3. En GitHub entra a **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`.
6. Guarda y espera a que GitHub publique el sitio.
7. Abre la URL HTTPS de GitHub Pages desde el celular.

El enlace tendrá una forma similar a:

`https://TU-USUARIO.github.io/navidad-ar/`

Sustituye `TU-USUARIO` por tu usuario real de GitHub.

## 6. Cómo funciona

- `marcadores.mind` contiene los cinco targets.
- `targetIndex` vincula cada imagen con su modelo.
- `targetFound` actualiza el panel cuando MindAR reconoce un marcador.
- `targetLost` oculta los controles cuando se pierde el marcador.
- `SpeechSynthesisUtterance` genera la voz desde el navegador; no se necesitan archivos MP3.
- Los botones permiten escuchar el saludo y revelar/escuchar una sorpresa.

## 7. Ajustes de escala y posición

Los modelos pueden tener escalas muy diferentes. Ajusta `scale` en cada `<a-gltf-model>`:

```html
scale="0.5 0.5 0.5"
```

Si el modelo es demasiado grande, prueba `0.1 0.1 0.1`. Si es pequeño, prueba `1 1 1` o `2 2 2`.

Puedes ajustar `position` para moverlo respecto al marcador:

```html
position="0 0.1 0"
```

Los valores de ejemplo no garantizan el tamaño correcto de tus GLB: cada modelo necesita calibración.

## 8. Consideraciones importantes

- La cámara solo funciona en HTTPS o localhost.
- La voz se activa al tocar los botones, para respetar las restricciones de reproducción automática de los navegadores.
- La voz disponible depende de las voces instaladas en el dispositivo. `es-ES` puede sonar distinto según el teléfono.
- No cierres la pestaña mientras se utiliza la experiencia.
- Modelos GLB grandes pueden tardar en descargar; optimízalos para móvil si es necesario.
- Prueba en los teléfonos que se utilizarán durante el concurso.
- MindAR reconoce un marcador a la vez en esta configuración (`maxTrack: 1`).
- Este proyecto usa CDN para A-Frame y MindAR, por lo que necesita conexión a Internet al abrir la experiencia.

## 9. Solución de problemas

**No abre la cámara**
- Comprueba que la URL empieza por `https://`.
- Concede permiso de cámara al navegador.
- Usa Chrome o Safari actualizado.
- Cierra otras aplicaciones que estén utilizando la cámara.

**No reconoce la imagen**
- Verifica que el archivo `marcadores.mind` está en la raíz.
- Revisa el orden de compilación y los índices.
- Prueba con mejor iluminación, enfoca la imagen y evita reflejos.
- Asegúrate de que el marcador impreso coincide con la imagen usada al compilar.

**No aparece el modelo**
- Revisa que el nombre y la ruta del GLB coincidan exactamente.
- Comprueba mayúsculas/minúsculas.
- Ajusta escala y posición.
- Abre las herramientas de desarrollador del navegador para revisar errores 404 o de carga.

**La voz no suena**
- Pulsa el botón de audio después de reconocer el marcador.
- Comprueba el volumen del teléfono.
- El dispositivo debe disponer de una voz en español para una pronunciación adecuada.

---
Departamento de Sistemas · Navidad AR 4.0
