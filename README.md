# 🌴 Selva 3D — Supervivencia en primera persona

Juego de supervivencia 3D en primera persona estilo *Green Hell*, construido desde cero con **Three.js** (WebGL, sin instalar nada). Se desarrolla **por fases**: cada fase se prueba jugándola antes de añadir la siguiente.

**Estado actual: FASE 1 — manos en primera persona, animadas** ✅ *(la Fase 0 ya está hecha y validada)*

## 🎮 Qué hay ahora (Fase 0 + Fase 1)

- Mapa vacío de 400×400 m (plano con textura de hierba generada, cielo y niebla — nada de objetos, a propósito)
- Personaje en primera persona: cámara a la altura de los ojos (1,7 m)
- Caminar (WASD), correr (SHIFT), saltar (ESPACIO) con gravedad y aterrizaje
- Mirar con el ratón (pointer lock) y límites del mapa
- **Manos modelo 3D real** ("Glove" de Quaternius, CC0): mano abierta low-poly con dedos, espejada izq/der, anclada a la cámara — con fallback a manos primitivas si el modelo no carga
- **Animaciones procedurales**: vaivén al caminar, más amplio al correr, brazos reaccionan al saltar, respiración al estar quieto
- **Balanceo de cámara al andar** y apertura sutil del FOV al correr
- **Golpe de prueba** (CLIC izq. en PC / toque rápido en móvil) — base para las animaciones de herramientas
- HUD de pruebas: posición (x, z, y) y FPS para validar físicas
- Soporte táctil básico (joystick + deslizar para mirar + botón de salto)
- Motor local: `libs/three.module.js` (r159 en módulos ES + GLTFLoader, sin CDNs — funciona offline)
- Carga de modelos: `models/manos.glb` vía GLTFLoader (ruta lista para árboles, ítems y fauna)
- **4 árboles de prueba** (avance Fase 4): modelo `models/arbol_pequeno.glb` plantados cerca del spawn con variación de escala/giro, recoloreados (corteza marrón, hojas verde jungla) y **colisión con el tronco** (no se atraviesan)
- **10 pinos con texturas** (avance Fase 4): `models/grupo_pinos.glb` trae 5 variantes en un archivo; el código las extrae por nodos, siembra mezcladas con alturas propias (incl. un pino enano), corrige los materiales del archivo (metallic que lavaba las texturas → mate; follaje semitransparente → recorte alfa), aplica tinte verde sobre el dorado original y **colisión con el tronco**. Se excluye la variante que viene modelada "caída"

## 🕹️ Controles

| Acción | PC | Móvil |
| --- | --- | --- |
| Mirar | Ratón (clic para capturarlo) | Deslizar en la mitad derecha |
| Caminar | WASD / flechas | Joystick (mitad izquierda) |
| Correr | SHIFT | — (luego) |
| Saltar | ESPACIO | Botón SALTAR |
| Golpe de prueba | CLIC izquierdo | Toque rápido en la mitad derecha |
| Liberar ratón | ESC | — |

## ▶️ Probar

Requiere servir por HTTP (módulos ES: `importmap` no funciona con doble clic en `file://`):

```bash
python3 -m http.server 8000
# http://localhost:8000
```

También corre directo en la preview del chat y en GitHub Pages.

## 🗺️ Plan de fases

| Fase | Contenido | Estado |
| --- | --- | --- |
| 0 | Mapa vacío + personaje FPS (movimiento, cámara, salto) | ✅ |
| 1 | Manos en primera persona + animaciones + golpe de prueba | ✅ actual |
| 2 | Primer objeto recogible en el suelo | ⬜ |
| 3 | Herramientas + animaciones de uso | ⬜ |
| 4 | Árboles y rocas interactivos (talar/picar) | ⬜ |
| 5 | Inventario + crafting (hacha, fogata, refugio) | ⬜ |
| 6 | Barras: salud / hambre / sed / energía / cordura | ⬜ |
| 7 | Ciclo día-noche, cocinar, dormir | ⬜ |
| 8 | Fauna (pacífica y peligrosa) | ⬜ |

## 🌐 Jugar online

https://bitocorleone01-tech.github.io/supervivencia-jungla/

## 🙏 Créditos

- Modelo de mano: **"Glove" por Quaternius** — licencia CC0 (uso libre, incluso comercial). Fuente: poly.pizza / quaternius.com

## 🗂️ Estructura

```
index.html                      ← juego (Fase 1)
models/manos.glb                ← modelo de mano (Quaternius, CC0)
models/arbol_pequeno.glb        ← árbol de prueba (3.088 tris)
models/grupo_pinos.glb          ← grupo con 5 variantes de pino (texturizado)
libs/three.module.js            ← motor Three.js r159 (módulos ES)
libs/addons/loaders/GLTFLoader.js        ← cargador de modelos .glb
libs/addons/utils/BufferGeometryUtils.js ← dependencia del cargador
screenshots/                    ← capturas de cada fase
README.md
```
