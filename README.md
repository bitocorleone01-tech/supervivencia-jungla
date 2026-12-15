# 🌴 Selva 3D — Supervivencia en primera persona

Juego de supervivencia 3D en primera persona estilo *Green Hell*, construido desde cero con **Three.js** (WebGL, sin instalar nada). Se desarrolla **por fases**: cada fase se prueba jugándola antes de añadir la siguiente.

**Estado actual: FASE 0 — mapa vacío + personaje jugable** ✅

## 🎮 Qué hay en Fase 0

- Mapa vacío de 400×400 m (plano con textura de hierba generada, cielo y niebla — nada de objetos, a propósito)
- Personaje en primera persona: cámara a la altura de los ojos (1,7 m)
- Caminar (WASD), correr (SHIFT), saltar (ESPACIO) con gravedad y aterrizaje
- Mirar con el ratón (pointer lock) y límites del mapa
- HUD de pruebas: posición (x, z, y) y FPS para validar físicas
- Soporte táctil básico (joystick + deslizar para mirar + botón de salto)
- Motor local: `libs/three.min.js` (r159, sin CDNs — funciona offline)

## 🕹️ Controles

| Acción | PC | Móvil |
| --- | --- | --- |
| Mirar | Ratón (clic para capturarlo) | Deslizar en la mitad derecha |
| Caminar | WASD / flechas | Joystick (mitad izquierda) |
| Correr | SHIFT | — (luego) |
| Saltar | ESPACIO | Botón SALTAR |
| Liberar ratón | ESC | — |

## ▶️ Probar

Abrir `index.html` en el navegador (funciona con doble clic / `file://`) o:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## 🗺️ Plan de fases

| Fase | Contenido | Estado |
| --- | --- | --- |
| 0 | Mapa vacío + personaje FPS (movimiento, cámara, salto) | ✅ actual |
| 1 | Manos en primera persona + animación al caminar | ⬜ |
| 2 | Primer objeto recogible en el suelo | ⬜ |
| 3 | Herramientas + animaciones de uso | ⬜ |
| 4 | Árboles y rocas interactivos (talar/picar) | ⬜ |
| 5 | Inventario + crafting (hacha, fogata, refugio) | ⬜ |
| 6 | Barras: salud / hambre / sed / energía / cordura | ⬜ |
| 7 | Ciclo día-noche, cocinar, dormir | ⬜ |
| 8 | Fauna (pacífica y peligrosa) | ⬜ |

## 🌐 Jugar online

https://bitocorleone01-tech.github.io/supervivencia-jungla/

## 🗂️ Estructura

```
index.html           ← juego (Fase 0) autocontenido
libs/three.min.js    ← motor Three.js r159 local
README.md
```
