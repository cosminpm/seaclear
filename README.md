# Misión SeaClear

Minijuego multijugador para clase: un robot submarino recoge basura del fondo del mar y los compañeros juegan desde el móvil.

**Jugar:** https://cosminpm.github.io/seaclear/

## Cómo se usa
1. Abre la página en el ordenador del proyector. Aparece un código QR.
2. Cada compañero escanea el QR con el móvil, escribe su nombre y elige equipo:
   - **Robot** (máximo 4): mueve el robot con el joystick y, al acercarse a un residuo, elige el efector final correcto (pinza, garra de 4 dedos, electroimán o red).
   - **Pez**: nada por el mar; cada choque con un robot lo avería y suma un punto para los peces.
3. Pulsa **Empezar partida** (90 segundos). Gana el equipo con más puntos (residuos recogidos frente a choques).

## Notas técnicas
- Un único `index.html`, sin servidor propio: los móviles se conectan al proyector por WebRTC con [PeerJS](https://peerjs.com/) (servidor de señalización público y gratuito).
- Todos los dispositivos necesitan internet. Algunas redes bloquean WebRTC; en ese caso, usar datos móviles.

Proyecto para la asignatura Materiales y Máquinas del Máster de Profesorado (UMU), basado en el proyecto europeo SeaClear2.0.
