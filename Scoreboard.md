## Settings.yml
En el directorio /plugins/TntTag/scoreboard, encontrara varios archivos yaml los cuales guardan las scoreboads en el juego, analizaremos el yaml llamado `default-scoreboard.yml`.

* `name: default` Nombre interno de la scoreboard (Con esto el plugin la identifica, no deben haber 2 iguales)
* `display_name: '&fDefault'` Nombre que se mostrara
* `title: '&e&lTNT TAG'` Titulo de la scoreboard
* `main_lobby:` Scoreboard del lobby
* `- ''`
* `- '&fPlayer: &a<player>'`
* `- ''`
* `- '&fWins: &a<wins>'`
* `- '&fLosses: &a<losses>'`
* `- '&fPlayed: &a<played>'`
* `- '&fMoney: &a<money>'`
* `- ''`
* `- '&ewww.example.net'`
* `game_lobby:` Scoreboard en el lobby del juego
* `- ''`
* `- '&fMap: &a<map>'`
* `- '&fPlayers: &a<aliveplayers>/<maxplayers>'`
* `- ''`
* `- '&f<state>'`
* `- '&fServer: &a<server>'`
* `- ''`
* `- '&ewww.example.net'`
* `game_ingame:` Scoreboard en la arena del juego
* `- ''`
* `- '&f<nextevent>:'`
* `- ' &a<time>'`
* `- ' '`
* `- '&fPlayers: &a <aliveplayers>'`
* `- ''`
* `- '&fMap: &a<map>'`
* `- '&fServer: &a<server>'`
* `- ''`
* `- '&ewww.example.net'`
* `game_finish:` Scorebord al finalizar el juego
* `- ''`
* `- 'Map: &a<map>'`
* `- ''`
* `- <state>`
* `- '&fServer: &a<server>'`
* `- ''`
* `- '&ewww.example.net'`
