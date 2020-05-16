## Item
En el directorio /plugins/TntTag/items, encontrara varios archivos yaml los cuales representan items dentro del juego, usted puede editarlos a su gusto.

Ejemplo: `Lobby.yml`
* `name: Lobby`
* `material: BED`
* `display_name: '&cLobby'`
* `description:`
* `- Go to the lobby`

## Market
En el directorio /plugins/TntTag/items, encontrara varios archivos yaml los cuales representan items, estos internamente son una extensión de `Item` que añade permiso o precios a los artículos, el modo de presentación es bastante parecido al anterior.

Ejemplo: `cool.yml`
* `name: cool`
* `permission: tnttag.scoreboard.cool` Permiso requerido para usar
* `price: 1500` Precio del articulo
* `material: PAPER`
* `display_name: cool`
* `description: []`
* `lore:`
*   `lock:` Descripción si no tienes acceso al item.
*   `- '&7&m------------------'`
*   `- '&fState: &c&lLOCK'`
*   `- '&7&m------------------'`
*   `unlock:` Descripción si tienes acceso al item.
*   `- '&7&m------------------'`
*   `- '&fState: &a&lUNLOCK'`
*   `- '&7&m------------------'`
