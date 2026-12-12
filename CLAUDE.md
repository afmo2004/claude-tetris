# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Comandos

Tetris en JavaScript vanilla con HTML5 Canvas. No hay dependencias, `package.json`, build, linter ni tests. Los cambios se verifican jugando en el navegador.

```bash
start index.html                # Windows: abrir directamente
python3 -m http.server 8000     # o servir en http://localhost:8000 (recomendado en el README)
```

## Arquitectura

Toda la lógica está en `game.js`, un script clásico (no un módulo ES) que se carga al final de `index.html` y arranca llamando a `init()`.

- **Estado global:** todo el estado mutable vive en variables `let` de nivel superior (`game.js:43`). `init()` las reinicia y también es el handler del botón de reinicio, así que cualquier estado nuevo debe reiniciarse ahí.
- **Índice de pieza:** el valor 1–7 identifica el tipo de pieza y es a la vez índice de `PIECES` y de `COLORS`. Las celdas de cada forma guardan ese valor, y `merge()` lo copia al tablero; por eso el tablero conoce el color de cada bloque (`0` = vacío). Añadir una pieza exige tocar `PIECES`, `COLORS` y el `* 7` de `randomPiece()`.
- **Posición de pieza:** `x`/`y` apuntan a la esquina superior izquierda de la matriz, que incluye celdas vacías. `x` puede ser negativa legítimamente; `collide()` solo evalúa las celdas ocupadas.
- **Fijado de piezas:** la gravedad en `loop()`, `softDrop()` y `hardDrop()` terminan en `lockPiece()`, que ejecuta `merge()`, `clearLines()` y `spawn()`. El fin de partida solo se detecta en `spawn()`, cuando la pieza nueva colisiona al aparecer.
- **Renderizado:** `draw()` repinta todo el tablero desde el estado en cada frame, así que los handlers de teclado solo mutan estado. `drawNext()` (solo desde `spawn()`) y `updateHUD()` (desde el handler de teclado, `softDrop()` y `clearLines()`) no corren por frame: un cambio en la puntuación fuera de esos caminos no se verá hasta la siguiente llamada.
- **Overlay:** el mismo `#overlay` sirve para pausa y Game Over; `game.js` escribe su texto según el estado.

## Acoplamientos entre archivos

- Las dimensiones de `<canvas id="board">` en `index.html` deben ser `COLS × BLOCK` por `ROWS × BLOCK`.
- `#next-canvas` mide 120 px porque `drawNext()` centra las piezas en una cuadrícula de 4 × 4 con celdas de `NB = 30` (constante local).
- `game.js` busca los elementos por `id` al cargar: renombrar un `id` en el HTML rompe el script.
- La velocidad inicial de `1000` ms aparece en `init()` y en la fórmula de `clearLines()`: hay que cambiar ambas.
- Los textos de interfaz y el README están en español.

## Tema claro/oscuro

- Los colores de `style.css` son variables CSS en `:root` (oscuro, por defecto) y `[data-theme="light"]` sobre `<html>`. Un color nuevo debe añadirse en ambos bloques.
- `setTheme()` en `game.js` aplica el tema, cambia `palette` (`COLORS` / `COLORS_LIGHT`, mismos índices 1–7), cachea `--grid` para `drawGrid()`, guarda la elección en `localStorage` y repinta `draw()`/`drawNext()`. El tema no se reinicia en `init()`.
- El botón `#theme-toggle` hace `blur()` tras el clic para que `Space` siga siendo caída.
