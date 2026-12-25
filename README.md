# Against Modern Pintxopote

Juego de 8 bits en una sola página: ruta de pintxopote por el barrio, 14 personajes, minijuegos, el evento RenoRock y multijugador con salas de 4 letras. En castellano y en euskera.

- `index.html`: el juego completo (HTML, CSS y JavaScript, sin compilación).
- `renorock.jpg`: cartel del evento.

## Multijugador

Las salas pasan por servidores MQTT públicos y gratuitos (EMQX, HiveMQ y shiftr.io), así que funcionan entre redes distintas. Se usan varios a la vez por si alguno falla. Solo viaja el estado de la partida: personaje, posición, bares, peleas y los últimos mensajes del chat. No es privado: quien sepa el código puede verlo y leer el chat.
