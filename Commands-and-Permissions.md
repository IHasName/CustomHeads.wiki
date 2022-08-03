## Main Command
Command: `/heads or /ch`\
Permission: `heads.use`

## Sub-Commands
### `add/remove`

add/remove is used to either add or delete Heads from your Collection. You can also save your Skin Texture Value to the Collection with the -t Parameter but requires `heads.use.saveastexture`

**Permission**: `heads.use.more`
### `search`

This Sub-Command is used to search for an Head in the Database of the Plugin.

**Permission**: `heads.use.more.search`
### `help`

This Command will give all Commands/Sub-Commands that are aviable in the Plugin

**Permission**: `heads.use`
### `write / undo`

With this Command you can write something with Alphabet Heads. BUT the Undo Command is still WIP so there is no guarantee of working properly. Because of that please only give the Command to Players you can trust!

**Permission**: `heads.use.more.write`
### `reload`

This Command will just reload all Configs from the Plugin.

**Permission**: `heads.admin`
### `firework`

This Command was an New Years special to celebrate New Year. It'll spawn an Head on the Ground (Fireworks Battery) and fire some Fireworks in the Air. The Battery lasts for 10 shots.

**Permission**: `heads.use.firework`
### `history`

This Command will show you the Get/Search History of an Player (It can either be specified for each Player with `heads.view.history.<playername>` or just `heads.view.history.*` for all Players).

### `get`

This Command will give you an Player Head from the Name specified before.

**Permission**: `heads.use.more.get`

## Other Permissions
### Permission to view:
* a Category: `heads.viewCategory.<categoryname>`\
`heads.viewCategory.*` will unlock all Categories and Heads for the Player (If you only want the Categories to be unlocked you need to copy [this](https://paste.ee/p/1Qyed) Permissions List for now)
  * heads.viewCategory.alphabet
  * heads.viewCategory.characters
  * heads.viewCategory.devices
  * heads.viewCategory.event_heads
  * heads.viewCategory.games
  * heads.viewCategory.misc
  * heads.viewCategory.pokemon
  * heads.viewCategory.blocks
  * heads.viewCategory.color
  * heads.viewCategory.emojis
  * heads.viewCategory.food
  * heads.viewCategory.interior
  * heads.viewCategory.mobs
* a Menu: Default -> `heads.view.menu.<menuname>` else it'll be the Permission defined in the associated `Json File` (e.g. settings.json)
* Permissions under the Categories: `heads.view.permissions`

### Unlocking Heads with Permissions:
Currently it's only possible to unlock all Heads with Permissions with `heads.unlockAllHeads.<category>`
