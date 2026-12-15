# 🌴 Selva 3D — Supervivencia en primera persona

Juego de supervivencia 3D en primera persona estilo *Green Hell*, construido desde cero con **Three.js** (WebGL, sin instalar nada). Se desarrolla **por fases**: cada fase se prueba jugándola antes de añadir la siguiente.

**Estado actual: FASE 1 — manos en primera persona, animadas** ✅ *(la Fase 0 ya está hecha y validada)*

## 🎮 Qué hay ahora (Fase 0 + Fase 1)

- Mapa vacío de 400×400 m (plano con textura de hierba generada, cielo y niebla — nada de objetos, a propósito)
- Personaje en primera persona: cámara a la altura de los ojos (1,7 m)
- Caminar (WASD), correr (SHIFT), saltar (ESPACIO) con gravedad y aterrizaje
- Mirar con el ratón (pointer lock) y límites del mapa
- **Manos/brazos low-poly en vista** (con reloj en la muñeca izquierda), anclados a la cámara
- **Animaciones procedurales**: vaivén al caminar, más amplio al correr, brazos reaccionan al saltar, respiración al estar quieto
- **Balanceo de cámara al andar** y apertura sutil del FOV al correr
- **Golpe de prueba** (CLIC izq. en PC / toque rápido en móvil) — base para las animaciones de herramientas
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
| Golpe de prueba | CLIC izquierdo | Toque rápido en la mitad derecha |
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

## 🗂️ Estructura

```
index.html           ← juego (Fase 1) autocontenido
libs/three.min.js    ← motor Three.js r159 local
screenshots/         ← capturas de cada fase
README.md
```
