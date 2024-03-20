A comically large magnet is a tool that pulls in nearby metallic items and entities towards the user.

# Crafting
| Ingredients  | Crafting Recipe |
| - | - |
| Block of Iron | <img width="300" alt="magnet_recipe" src="https://github.com/wleethecoder/Thingamabobs-And-Doohickeys-Minecraft-Mod/assets/22279836/6b420d49-b12e-4993-b28f-6f4f8aa5c26d"> |

# Usage
As long as it is equipped in the main hand or offhand slot, the comically large magnet requires no input from the user. The gadget only works when the user is a player. It has a durability of 250.
## Breaking blocks
For every 0.5 seconds, the comically large magnet instantly destroys metallic ores that are in a 8x8x8 cube centered around the user, effectively making its mining range 4 blocks.
## Stealing items
As long as they have room in their inventory, a comically large magnet user automatically picks up dropped metallic items within a 12x12x12 cube centered around the user. Entities within this 6-block range are forced to drop metallic items equipped in the main hand or offhand slot. This gadget can effectively neutralize mobs that use metallic weapons, such as vindicators, vexes, and (zombified) piglins.
## Pulling in metallic entities
Entities wearing metallic armor, iron golems, minecarts, and explosive pastries within a 12x12x12 cube centered around the comically large magnet user are pulled towards that user. Pulled entities are forcibly dismounted from whatever they are riding. In the case of minecarts, they drag their passengers with them. The user can drag those entities with them even when flying with an elytra; however, minecarts will not be able to keep up.
## Enchantments
| Name | Max Level | Method |
| - | - | - |
| Fortune | III | <img width="100" alt="Screenshot 2024-01-06 at 12 33 19 AM copy" src="https://github.com/wleethecoder/Thingamabobs-And-Doohickeys-Minecraft-Mod/assets/22279836/b2b46e16-a737-445e-b57c-8a10249244fa"> |
| Silk Touch | I | <img width="100" alt="Screenshot 2024-01-06 at 12 33 19 AM copy" src="https://github.com/wleethecoder/Thingamabobs-And-Doohickeys-Minecraft-Mod/assets/22279836/b2b46e16-a737-445e-b57c-8a10249244fa"> |
| Unbreaking | III | <img width="100" alt="Screenshot 2024-01-06 at 12 33 19 AM copy" src="https://github.com/wleethecoder/Thingamabobs-And-Doohickeys-Minecraft-Mod/assets/22279836/b2b46e16-a737-445e-b57c-8a10249244fa"> |
| Mending | I | <img width="50" alt="Screenshot 2024-01-06 at 12 33 19 AM" src="https://github.com/wleethecoder/Thingamabobs-And-Doohickeys-Minecraft-Mod/assets/22279836/e19fb37a-0d6e-4f59-9581-a8cc20d4ccf6" align="right"> |
| Curse of Vanishing | I | <img width="50" alt="Screenshot 2024-01-06 at 12 33 19 AM" src="https://github.com/wleethecoder/Thingamabobs-And-Doohickeys-Minecraft-Mod/assets/22279836/e19fb37a-0d6e-4f59-9581-a8cc20d4ccf6" align="right"> |

# Configurations
## Magnet affects player
Server-side config. If this is set to true, players using magnets can pull in other players that are wearing metallic armor. Severe bullying may occur in multiplayer servers. Default value is false.

# Trivia
* It was not until the developer finished implementing the comically large mallet that he found out copper and gold are not magnetic. However, the developer does not seem to care anyways.
* Even though netherite is partially composed of gold, it is not affected by comically large magnets because the developer considered that feature to be too broken.
* The way the comically large magnet decides if an item or ore is metallic is by checking the name. For example, "iron_sword" contains the word "iron," so it gets picked up by the magnet. To the developer's disappointment, there is no efficient way to check a particular item's crafting recipes. The best algorithm to do this has a time complexity of `O(n*m)`, where `n` is the number of recipes and `m` is the number of items per recipe, making it undesirable.
* This gadget was implemented in less than 3 days.