### Global Permissions
| Command | Permission | Details
|:---     |:---        |:---
| /chestcommands, /cc | - | Main command. Info about version, developer, and help commands.
| /cc help | chestcommands.command.help | List of commands.
| /cc reload | chestcommands.command.reload | Reloads the plugin.
| /cc open <file> | chestcommands.command.open | Open any menu loaded by the plugin directly. You also need the permissions for the menu itself.
| /cc open <file> [player] | chestcommands.command.open.others | Opens a menu for another player. It will give you access to all the menus.
| /cc list | chestcommands.command.list | List of correctly loaded menus.
| | chestcommands.update | Receive update notifications on join.
| | chestcommands.open.`[filename]`.yml | Required to open a menu with the configured command, or from other menus.
| | chestcommands.economy.bypass | Bypass economy costs.
| | chestcommands.sign | Required to create menu signs.