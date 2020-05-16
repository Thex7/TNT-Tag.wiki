## Settings.yml
En el directorio /plugins/TntTag, encontrara un archivo llamado `settings.yml` en el encontrara algo parecido a lo siguiente.

* `auto_arena: false` Establece si te envia a un lobby local o te mete a una arena al entrar al servidor (de momento no hace nada)
* `time_to_start_arena: 10` Tiempo para que inicie la arena luego de cumplir los requisitos
* `time_to_stop_arena: 10` Tiempo para que se reinicie la arena luego de que acabe el juego.
* `time_to_end: 240` Tiempo maximo que puede durar una arena (de momento no hace nada)
* `stats_mode: flat` Modo en el que se guardaran las stats (de momento la única)
* `server: '#1'` Nombre del servidor
* `chat_format: '&d<spectator>&r<prefix> &a<player>&8: &f<message>'` Formato del chat
* `spectator_prefix: '&d[SPECTATOR]'` Prefijo del modo espectador
* `time_to_explode: 15` Tiempo para que explote la tnt
* `time_to_select_players: 5` Tiempo para que se seleccione un jugador luego que exploto la tnt
* `min_players_to_teleport: 5` Minimo de jugadores para que comience a teletransportarlos al punto de spawn
* `store_scoreboard: true` Activa el selector de scoreboards
* `waiting: Waiting...` Estado de la arena en modo de espera.
* `starting: Starting` Estado de la arena cuando inicia.
* `ingame: Ingame` Estado de la arena cuando esta en juego.
* `ending: Ending` Estado de la arena cuando esta terminando.
* `restarting: Restarting` Estado de la arena cuando esta reiniciando.
* `lobby: world@129.21988520112652@64.0@161.52627869663073@-217.32079@21.963676` Localización del lobby principal.

## Lang.yml
En el directorio /plugins/TntTag, encontrara un archivo llamado `lang.yml` en el encontrara algo parecido a lo siguiente.

* `welcome_message: '&eWelcome to my server'`
* `player_join_arena: '&7<player> &ehas joined the game &e(&7<aliveplayers>&e/&7<maxplayers>&e)'`
* `player_left_arena: '&7<player> &ehas retired from the game (&7<onlineplayers>&e/&7<maxplayers>&e)'`
* `player_left_arena_ingame: '&7<player> &ehas quit'`
* `arena_start_counter: '&eThe game will start in &c<count> &eseconds'`
* `arena_start: '&eThe game has started'`
* `tnt_tag: '&c'`
* `default_tag: '&f'`
* `change_target: '&7<player> is IT!'`
* `boom_target: '&7<player> &eblew up!'`
* `tagged_other: '&aYou tagget &7<prefix><target>!'`
* `tagged_me: '&7<prefix><player> &cTagged you!'`
* `teleport_to: '&7Teleport to <player>'`
* `award_message:`
* * `- "\xa7a\xa7l------------------------------------------"`
* * `- TNT TAG`
* * `- ''`
* * `- "\xa7e1st Place\xa78 - <winner>"`
* * `- "\xa762nd Place\xa78 - <second>"`
* * `- "\xa7c3rd Place\xa78 - <three>"`
* * `- ''`
* * `- "\xa7a\xa7l------------------------------------------"`
* * `- ''`
* `speed_x1: '&aSpeed x1'`
* `speed_x2: '&aSpeed x2'`
* `speed_x3: '&aSpeed x3'`
* `speed_x4: '&aSpeed x4'`
* `speed_x5: '&aSpeed x5'`
* `purchase_complete: '&aPurchase completed!'`
* `purchase_canceled: '&aPurchase canceled!'`
* `no_permissions: '&cYou don''t have permission'`
* `round_bonus: '&6+<amount> coins (Round Bonus)'`
* `goal_tag: '&cTag someone'`
* `goal_run: '&aRun away!'`
* `goal_tag_message: '&cYou started as IT! Give it to someone else quickly!'`
* `goal_run_message: '&aYou did NOT start as IT!'`
