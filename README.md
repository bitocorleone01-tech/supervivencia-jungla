# 🌴 Selva 3D — Supervivencia en primera persona

Juego de supervivencia 3D en primera persona estilo *Green Hell*, construido desde cero con **Three.js** (WebGL, sin instalar nada). Se desarrolla **por fases**: cada fase se prueba jugándola antes de añadir la siguiente.

**Estado actual: TERRENO GREEN HELL + MÚSICA + EFECTOS + CRAFTEO + TALAR — supervivencia completa de base** ✅ *(Fases 0, 1 y 2 ya validadas)*

## 🎮 Qué hay ahora (Fase 0 + 1 + 2 + terreno + música + crafteo + talar)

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
- **TERRENO estilo Green Hell**: valle selvático central de 240×240 m (antes 400×400 plano) rodeado de **montañas de 40-50 m que cierran el mapa**. Alturas generadas proceduralmente con ruido fractal determinista (semilla fija → mismo mapa siempre): suelo ondulado ±1,5 m, 4 lomas suaves (6-9 m), crestas irregulares y escarpes en el perímetro que impiden salir
- **Color por vértice según altura y pendiente**: hierba de jungla con manchas en el valle, banda de tierra y **roca gris en las laderas empinadas**; neblina selvática verde-gris que funde las montañas con el cielo
- **Física sobre el relieve**: el jugador camina sobre la altura real del terreno (muestreo bilineal), sube pendientes de hasta 45°, **desliza por las laderas** cuando el paso está bloqueado y queda pegado al suelo al bajar; las montañas actúan de muro natural (sin salirse del mapa)
- **Jungla densificada y anclada al relieve**: 10 árboles (≈9 m) y 22 pinos (7-12 m, 4 de ellos en las laderas de las montañas) — escala ×2 para tamaño realista junto al jugador; colisión de tronco acorde (radio 1,1-1,2 m); árboles, piedras y ramas se apoyan sobre la altura real del terreno
- **ÁRBOL GIGANTE DE BRASIL** (modelo subido por el usuario, `models/arbol_brasil.glb`): **6 ejemplares de 15-18 m — los más grandes del mapa** — con copa de ~15 m de ancho; uno se ve desde el spawn. Trae sus propios colores (hojas verde jungla, tronco marrón) y es muy liviano (932 tris); solo se fuerza acabado mate, hojas de doble cara y colisión de tronco proporcional (radio 1,5 m)
- **4 árboles de prueba** (avance Fase 4): modelo `models/arbol_pequeno.glb` plantados cerca del spawn con variación de escala/giro, recoloreados (corteza marrón, hojas verde jungla) y **colisión con el tronco** (no se atraviesan)
- **10 pinos con texturas** (avance Fase 4): `models/grupo_pinos.glb` trae 5 variantes en un archivo; el código las extrae por nodos, siembra mezcladas con alturas propias (incl. un pino enano), corrige los materiales del archivo (metallic que lavaba las texturas → mate; follaje semitransparente → recorte alfa), aplica tinte verde sobre el dorado original y **colisión con el tronco**. Se excluye la variante que viene modelada "caída"
- **FASE 2 — ítems recogibles**: piedra grande, piedra pequeña y rama (`models/piedra_grande.glb`, `piedra_pequena.glb`, `rama.glb`) tiradas por el suelo cerca del spawn (2 grandes, 4 pequeñas, 4 ramas)
- **Recoger con clic/toque** (alcance 2,3 m, el ítem más cercano)
- **Piedra grande**: se carga en la mano derecha (ocupa su lugar, el guante se oculta) y **no se puede guardar** en la mochila; solo una a la vez
- **Piedra pequeña y rama**: se guardan en la mochila con contador (la pequeña escala 0,20 m vs 0,55 m de la grande en el suelo)
- **Mochila 🎒**: botón en pantalla + tecla **E** (PC); panel con botón **✕** para cerrar, contador de ramas y piedras pequeñas, y estado de la piedra grande cargada
- Limpieza de geometría de la piedra grande (vértices atípicos del archivo que descuadraban su posición)
- **MÚSICA AMBIENTE ESTILO GREEN HELL** — alegre y natural, sintetizada en vivo con Web Audio API, **sin archivos de audio** (cero descargas, funciona offline, bucle infinito):
  - Pad luminoso de acordes mayores (C-G-Am-F) con filtro claro y reverb propia
  - Flauta pentatónica mayor (C-D-E-G-A) con vibrato; a veces frases de 2 notas
  - Percusión tribal suave: tambor grave + shaker de semillas
  - Jungla viva realista: pájaros casi constantes con 3 cantos distintos (gorjeo, trino, silbido doble) que rotan por el estéreo, 2 capas de insectos y brisa lenta de fondo
  - Botón 🔊 en pantalla (móvil) y tecla **M** (PC); arranca al pulsar JUGAR (los navegadores exigen un gesto)
- **EFECTOS DE JUEGO** (Web Audio, canal separado — la tecla M solo silencia la música):
  - **Pasos** sincronizados con el vaivén de las manos: un golpe grave de pie + roce de hierba, con variación natural de tono; al **correr** suenan más rápido y más fuertes
  - **Aterrizaje**: golpe sordo con un poco de tierra al caer de un salto o una caída
  - **Recoger ítems**: la piedra suena con dos clacs agudos + thud al levantarla (la grande igual al cargarla en la mano); la rama con golpe seco de madera
  - Todo con un toque de reverb exterior y sin archivos de audio
- **FASE 3.1 — CRAFTEO: hacha de piedra** (modelo subido por el usuario, `models/hacha_piedra.glb`, trae textura propia; solo se bajó el metallic que lavaba la textura):
  - Tocar un ítem de la mochila muestra tres acciones: **Usar · Agregar · Soltar**
  - **Agregar** lo manda al **espacio de crafteo rústico** a la derecha; los ítems se apilan uno sobre otro con caída realista (la rama cae encima de la piedra) y con clic sobre uno vuelve a la mochila
  - **CRAFTEAR** con 1 piedra pequeña + 1 rama → 🪓 **hacha de piedra** (queda en la mochila); receta incorrecta → mensaje "**No hay receta para esa combinación**"
  - **Usar** equipa el hacha en la mano derecha con agarre diagonal (como la piedra grande; al quitarla vuelve el guante); **Soltar** la tira al mundo delante del jugador
  - Bloqueo mutuo: con el hacha en la mano no se puede cargar la piedra grande y viceversa
  - La **piedra grande** también se suelta desde la mochila (fila "en la mano" → **SOLTAR**): vuelve al mundo delante del jugador con su escala original y el guante se restaura
  - Sonidos propios: colocar/retirar del espacio, tres clacs de tallado + golpe de madera + brillo al craftear, zumbido grave de fallo, equipar y soltar
  - En **pantalla vertical** las ventanas pueden quedar encimadas: tocar una la trae al frente (crafteo ⇄ mochila, alternando); el crafteo tiene **✕** para cerrarlo y un botón **⚒** para reabrirlo si quedaron ítems adentro (se oculta si el espacio queda vacío); los avisos del juego salen como **toast** arriba y ya no abren el crafteo solos
- **FASE 3.2 — TALAR ÁRBOLES** (modelos subidos por el usuario: `models/tronco.glb`, `models/rama_larga.glb`, `models/tocon.glb`):
  - Con el **hacha equipada**, golpear un árbol (**4 hachazos**, el árbol se sacude con cada golpe) lo tumba: **caída animada** que acelera como la gravedad alejándose del jugador, con **crujido de madera** durante la caída y **golpe final** contra el suelo con hojas; sin hacha avisa "Necesitás un hacha para talar árboles"
  - Del árbol caído salen **1 tronco + 2 ramas largas + 2 ramas pequeñas** (las pequeñas tiradas alrededor, todas ancladas al relieve) y en la base queda el **tocón** (tronco pequeño restos de árbol, con sus anillos a la vista)
  - El **tocón**: si no se corta en **45 s**, el árbol **vuelve a crecer** en el mismo lugar (brote animado desde el 6% hasta el tamaño original + sonido de rebrote); si se **corta** (2 hachazos) da **2 ramas pequeñas** para la mochila y ese tocón **ya no rebrota**
  - El **tronco no se guarda en la mochila**: parado cerca aparece el panel rústico **Juntar / Romper** — **Juntar** lo arrastra por el suelo delante del jugador (con roce de madera; un toque lo suelta donde esté) y **Romper** lo parte en **4 ramas pequeñas** (3 crujidos)
  - Las **ramas largas tampoco van a la mochila**: se cargan en la **mano izquierda** (quede el hacha libre en la derecha) en diagonal sobre el antebrazo y se sueltan con un toque cuando no hay nada cerca
  - Los 3 tipos de árbol del mapa son talables: pequeños (10), pinos (23) y gigantes de Brasil (6)

## 🕹️ Controles

| Acción | PC | Móvil |
| --- | --- | --- |
| Mirar | Ratón (clic para capturarlo) | Deslizar en la mitad derecha |
| Caminar | WASD / flechas | Joystick (mitad izquierda) |
| Correr | SHIFT | — (luego) |
| Saltar | ESPACIO | Botón SALTAR |
| Golpe / recoger | CLIC izquierdo | Toque rápido en la mitad derecha |
| Abrir/cerrar mochila | **E** o botón 🎒 | Botón 🎒 |
| Música sí/no | **M** | Botón 🔊 |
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
| 1 | Manos en primera persona + animaciones + golpe de prueba | ✅ |
| 2 | Primer objeto recogible en el suelo (+ mochila básica) | ✅ |
| 2.5 | Terreno estilo Green Hell: valle selvático + montañas perimetrales | ✅ actual |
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
index.html                      ← juego (terreno Green Hell + recolección)
models/manos.glb                ← modelo de mano (Quaternius, CC0)
models/arbol_pequeno.glb        ← árbol de prueba (3.088 tris)
models/grupo_pinos.glb          ← grupo con 5 variantes de pino (texturizado)
models/arbol_brasil.glb          ← árbol gigante de Brasil (subido por el usuario; 932 tris)
models/hacha_piedra.glb          ← hacha de piedra (subida por el usuario; 236 tris, textura propia)
models/tronco.glb                ← tronco que suelta el árbol talado (subido por el usuario; 202 tris)
models/rama_larga.glb            ← rama larga que suelta el árbol talado (subida por el usuario; 304 tris, textura propia)
models/tocon.glb                 ← tocón restos del árbol talado (subido por el usuario; 344 tris, textura propia)
models/piedra_grande.glb        ← piedra grande (se carga en la mano)
models/piedra_pequena.glb       ← piedra pequeña (va a la mochila)
models/rama.glb                 ← rama (va a la mochila, texturizada)
libs/three.module.js            ← motor Three.js r159 (módulos ES)
libs/addons/loaders/GLTFLoader.js        ← cargador de modelos .glb
libs/addons/utils/BufferGeometryUtils.js ← dependencia del cargador
screenshots/                    ← capturas de cada fase
README.md
```
