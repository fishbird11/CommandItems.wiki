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
| HelpMenu | Sent when someone types /commanditems without a proper first argument | /commanditems give {player} {item} {amount} - Give an item to a player\n/commanditems iteminfo - Gives you the material, name, and lore of an item in your hand\n/commanditems reload - Reloads the config file |