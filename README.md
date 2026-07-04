# IMPOSTORES

Juego de deducción social para navegador inspirado en Among Us: tú contra 9 bots con IA, en un solo archivo HTML sin dependencias.

> Proyecto de fans con código y arte 100 % originales. No está afiliado a Innersloth ni usa sus assets.

## Cómo jugar

1. Descarga o clona el repositorio.
2. Abre `impostores.html` en cualquier navegador moderno (doble clic). No requiere servidor ni instalación.

## Características

- Mapa de nave espacial con 14 salas y pasillos, cámara con visión limitada por rol.
- 10 jugadores: tú + 9 bots. 1–2 impostores asignados al azar (rol forzable en el lobby).
- **Tripulante:** 16 tareas repartidas en 7 tipos de minijuego (cables, mantener presionado, escaneo, clics, secuencia de memoria, deslizador, sincronización) y barra de progreso global.
- **Impostor:** matar con cooldown, ventilaciones conectadas, tareas falsas y 5 sabotajes: luces, reactor, oxígeno, comunicaciones y puertas.
- **Social:** reportar cuerpos, botón de emergencia, fase de discusión con chat donde los bots acusan y se defienden según lo que presenciaron, votación con expulsión y confirmación.
- **IA de bots:** memoria de a quién vieron y dónde, testigos de asesinatos y ventilaciones, sistema de sospecha, coartadas; los bots impostores cazan, mienten y se cubren entre sí.
- Fantasmas que siguen completando tareas, minimapa, sonidos sintetizados y condiciones de victoria estándar.

## Controles

| Tecla | Acción |
|---|---|
| WASD / Flechas | Moverse |
| E | Usar (tarea, panel, botón de emergencia) |
| R | Reportar cuerpo |
| Q | Matar (impostor) |
| F | Entrar/salir de ventilación (impostor) |
| TAB | Menú de sabotaje (impostor) |
| M | Mapa |
| ESC | Cerrar ventanas |

## Configuración (lobby)

Nombre, color, rol (aleatorio/tripulante/impostor), número de impostores y de bots, cooldown de matar y velocidad.

## Tecnología

HTML5 Canvas + JavaScript puro en un único archivo. Pathfinding BFS sobre rejilla, audio con WebAudio, sin librerías externas.

## Licencia

MIT — ver [LICENSE](LICENSE).
