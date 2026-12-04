# Bohórquez: El Inca del Tucumán

Juego 3D estilo Nintendo DS sobre Pedro Chamijo, después llamado Bohórquez, el «Inca del Tucumán» (1656-1659).

## ▶ Jugar
**https://darthfafo.github.io/bohorquez/**

Prototipo jugable del **Capítulo 1: Cádiz, 1620**.

| Tecla | Acción |
|---|---|
| WASD / flechas | Mover |
| E / Espacio | Hablar, usar, avanzar diálogo |
| Shift | Caminar despacio |
| 1–4 / Tab | Pestañas: Controles, Mapa, Objetivos, Inventario (Esc cierra) |
| G | Gráficos: HD (por defecto) o retro DS pixelado |
| *Celular:* mantener y deslizar | Mover (joystick donde apoyás el dedo) |
| *Celular:* toque corto | Hablar, usar, avanzar; tocar una opción la elige |
| Enter | Empezar |

## Documentación
- [Propuesta del primer nivel](PROPUESTA.md)

## Correr localmente
```bash
python3 -m http.server 8137
```
y abrir http://localhost:8137

Los mapas de `img/` (Juan de la Cosa, 1500, y el mapa de Vinlandia) se usan como fondo de la placa de capítulo y de los paneles.

Hecho con [Three.js](https://threejs.org) en un solo archivo HTML, sin build.
