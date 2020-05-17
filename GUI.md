## Inventario
TNT-Tag almacena todos sus inventarios en el directorio `/plugins/TntTag/gui` esto hace que sean editables por el administrador del servidor. Los archivos yaml de los inventarios tienen la siguiente estructura:

`Archivo: ScoreboardStore.yml`

* `name: ScoreboardStore` Identificador interno
* `title: '&8Scoreboard'` Titulo del inventario
* `rows: 2` Numero de filas del inventario
* `contents:` Contenido del inventario
* `- 0,blood` 0 hace referencia al slot, blood hace referencia al nombre del item que lo rellenara.
* `- 1,cool`
* `- 2,default`
* `- 3,fire`
* `- 4,fire`
* `- 5,leaf`
* `- 6,magic`
* `- 7,snow`
* `- 8,steel`
* `- 9,sun`

NOTA: "blood" hace referencia al item blood, almacenado en plugin/TntTag/market/blood.yml.