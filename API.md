* `ArenaChangeTargetEvent` -> Se llama cuando un jugador pasa la TNT a otro
* `ArenaSelectTargetEvent` -> Se llama cuando la arena selecciona a un jugador para llevar la TNT
* `ArenaBoomEvent` -> Se llama cuando la TNT explota
* `ArenaRoundChangeEvent` -> Se llama cuando la arena avanza una ronda

* `ArenaPreStartEvent` -> Se llama cuando se cumplieron los requisitos para iniciar el juego
* `ArenaStartEvent` -> Se llama cuando el juego empieza
* `ArenaFinishEvent` -> Se llama cuando se cumplieron los requisitos para finalizar el juego

* `GPlayerJoinArenaEvent` -> Se llama cuando un jugador entra en la arena
* `GPlayerQuitArenaEvent` -> Se llama cuando un jugador sale de la arena
* **LeaveReason** -> Enum, razones por las que el jugador salio de la arena
* * _ENDGAME_ -> Salio por que el juego termino y la arena necesitaba reiniciarse
* * _LEAVE_ -> Salio por algun mecanismo dentro del juego (la cama que te lleva al lobby)
* * _DISCONNECTED_ -> Salio por que se retiro del servidor
* `GPlayerDeathEvent` -> Se llama cuando un jugador muere (explota)
* `GPlayerReturnLobbyEvent` -> Se llama cuando un jugador retorna al lobby