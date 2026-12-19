# CLAUDE.md

Este archivo ofrece orientación a Claude Code (claude.ai/code) cuando trabaja con el código de este repositorio.

## Idioma

Todo lo que se escriba en este repositorio debe estar **en español**: documentos nuevos (README, notas, guías), comentarios de código, mensajes de commit y textos de la interfaz del juego. Los identificadores del código (variables, funciones, clases) se mantienen como están, en inglés.

## Proyecto

Clon de Asteroids en HTML5 Canvas y JavaScript puro (ES6+). Sin dependencias, sin bundler, sin `package.json`, sin tests y sin linter. Los textos de la interfaz y los comentarios están en español.

## Cómo ejecutarlo

- Abre `index.html` directamente en el navegador, o sírvelo con `npx serve .` y visita <http://localhost:3000>.
- No hay paso de compilación: edita `game.js` y recarga la página.

## Arquitectura

Toda la lógica del juego vive en un único archivo, `game.js`, cargado como script clásico por `index.html` (modo estricto, ámbito global). `index.html` solo aporta el `<canvas id="canvas" width="800" height="600">`; las constantes `W`/`H` de `game.js` deben coincidir con esos atributos del canvas.

Estructura de `game.js` (de arriba abajo):

- **Input**: `keys` (estado de teclas mantenidas, por `e.code`) y `justPressed` (detección de pulsación única). Usa `pressed(code)` para consumir una pulsación puntual (reinicia el indicador); lee `keys[...]` para entradas mantenidas. El disparo usa `pressed('Space')`, así que mantener Espacio no dispara en automático.
- **Clases de entidades** (`Bullet`, `Asteroid`, `Ship`, `Particle`): cada una tiene `update(dt)` y `draw()` y dibuja directamente con el `ctx` global. Las entidades se marcan para eliminar con `dead = true` / `ttl`; el bucle del juego las filtra en lugar de usar `splice` durante la iteración.
- **Estado del juego**: variables `let` globales (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`) más una cadena `state`: `'playing' | 'dead' | 'gameover'`. `initGame()` lo reinicia todo; `nextLevel()` se invoca cuando `asteroids` queda vacío y genera `3 + level` asteroides.
- **`update(dt)`**: primero ramifica según `state` (`gameover` espera Espacio para reiniciar; `dead` ejecuta un temporizador de reaparición de 2 s mientras asteroides y partículas siguen moviéndose); después ejecuta el paso de `playing`: input → actualización de entidades → colisiones bala/asteroide → colisión nave/asteroide → comprobación de nivel completado.
- **Bucle principal**: `requestAnimationFrame` con `dt` en segundos, limitado a 0.05 s. Todo el movimiento depende de `dt` (velocidades en px/s).

Convenciones importantes:

- El campo de juego es toroidal: las posiciones usan `wrap(v, max)`; no hay colisiones con los bordes.
- Las colisiones son circulares, con `dist()` y el `radius` de cada entidad. Nave contra asteroide usa `a.radius * 0.82` como hitbox permisiva y se omite mientras `ship.invincible > 0` (3 s tras cada `reset()`, con parpadeo).
- El tamaño del asteroide va de 1 a 3 e indexa las tablas paralelas `RADII`, `SPEEDS` y `POINTS` (el índice 0 no se usa). Añadir un tamaño o cambiar la puntuación implica actualizar las tres; `split()` genera dos asteroides de `size - 1`.
- Las balas nacen en la nariz de la nave (`NOSE = 21`), con velocidad 520, `ttl` de 1.1 s y enfriamiento de 0.2 s.

## Advertencias

- El `README.md` describe power-ups y un asteroide tipo "estrella fugaz", pero ninguno existe en `game.js`; la tabla de puntos del README sí coincide con el código (grande 20, mediano 50, pequeño 100).
