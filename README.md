# Misión SeaClear

Minijuego multijugador para clase: robots submarinos limpian el fondo del mar y los compañeros juegan desde el móvil.

**Jugar:** https://cosminpm.github.io/seaclear/

## Cómo se usa
1. Abre la página en el ordenador del proyector. Aparece un código QR.
2. Cada compañero lo escanea con el móvil, escribe su nombre y elige equipo:
   - **Robot** (máximo 4): con el joystick busca residuos. Cerca de uno, el sensor dice qué es y hay que elegir la herramienta correcta. Si se equivoca, el robot se atasca un momento. Después tiene que **subir la basura al barco SeaCAT**. El neumático lo sube directamente la grúa del barco.
   - **Pez**: choca con los robots para averiarlos; si un robot lleva basura, se le cae. Tiene botón de **turbo**.
3. Pulsa **Empezar partida** (60, 90 o 120 s, con cuenta atrás).
   - Ganan los **robots** si limpian todo el fondo antes de que acabe el tiempo.
   - Ganan los **peces** si queda basura al terminar.

Si hay pocos jugadores, en la sala se pueden **añadir bots** de robot y de pez que juegan solos (también sirven para hacer una demostración).

## Herramientas (según el proyecto SeaClear2.0)
| Residuo | Herramienta |
|---|---|
| Botella de plástico | Garra de 4 dedos (Smart Grapple) |
| Lata de conserva (acero) | Electroimán (Smart Grapple) |
| Tapones y plásticos pequeños | Red (SeaBees) |
| Neumático | Grúa con cable (barco SeaCAT) |

## Notas técnicas
- Un único `index.html`, sin servidor propio. Los móviles se conectan al proyector por WebRTC con [PeerJS](https://peerjs.com/) (servidor de señalización público y gratuito); el proyector calcula toda la partida.
- Las librerías externas se cargan con comprobación de integridad (SRI).
- Todos los dispositivos necesitan internet. Algunas redes bloquean WebRTC; en ese caso, usar datos móviles.
- La página del proyector no debe recargarse durante la partida: cada carga genera un código de unión nuevo.

Proyecto para la asignatura Materiales y Máquinas del Máster de Profesorado (UMU), basado en el proyecto europeo SeaClear2.0.
