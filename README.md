# Against Modern Pintxopote

Juego de 8 bits en una sola página: ruta de pintxopote por el barrio, 14 personajes, minijuegos, el evento RenoRock y multijugador con salas de 4 letras.

- `index.html`: el juego completo (HTML, CSS y JavaScript, sin compilación).
- `renorock.jpg`: cartel del evento.
- `peerjs.min.js`: [PeerJS](https://peerjs.com) 1.5.5 (licencia MIT), para conectar los móviles entre sí.

## Multijugador

Quien crea la sala hace de centro: tiene que mantener el juego abierto. El servidor público de PeerJS solo presenta a los jugadores; después los datos van de móvil a móvil.
