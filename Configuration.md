# Messages
Almost every message that the plugin sends can be configured
| Message | Purpose | Default |
| --- | --- | --- |
| Usage | Sent when a player types an incorrect command format | &4Error: &cUsage - {usage} |
| IncorrectNumber | Sent when the number a player entered is not a number | &4Error: &cThe amount you entered is not a number
| IncorrectPlayer | Sent when a player typed in the command is not online | &4Error: &cThat player is not online |
| IncorrectItem | Sent when a player tries to give an item that is not configured | &4Error: &cThat item is not defined in the config |
| Give | Sent when an item is successfully given to a player | &aYou have given {player} {amount} of {item} |
| PermissionError | Sent when a player does not have permission to run a command | &4Error: &cYou do not have permission to run that command |
| HelpMenu | Sent when someone types /commanditems without a proper first argument | Too long |

# Items

### Item
The item is the material that the CommandItem is made of. In the example in the config file, the material is PAPER. Here is a list of items: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html

### Name
The name is what the display name of the item is. This is what shows when you hold the item. 

### Redeemable
Whether or not the item will be taken when used.<br>
`true`: The item will be taken when the command is executed<br>
`false`: The item will remain in the player's inventory

### Lore
The text below the name of the item that shows when you hover over the item. This should be formatted in a list.

### Commands
A list of all commands (without the `/`!) that will be executed from the console when a player uses a CommandItem. If you would like the command to be run from the player when executed, just add the word "player" before the command. For example, if you want the player that is holding the item to execute `/summon spider`, you would type `- player summon spider`.