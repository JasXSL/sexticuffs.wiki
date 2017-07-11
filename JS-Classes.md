These are javascript classes (obivously on the global scope)

| Classname | Args | Extends | Description |
| --- | --- | --- | --- |
| Game | - | - | Main handler for the app. Handles preloading, multiplayer icons, menu, character loading |
| GameAudio | - | - | Handles music and sound effects. |
| AI | - | - | Static class handling AI play. |
| AIChat | character | - | Statically contains a library of AI Chat texts. Also instantiated on NPCs, accepting custom events and outputting AI chats. Contains the subclass AIChat.asset which extends Asset and contains a text and conditions for the text. |
| Battle | Page, Campaign, CampaignStage | - | Class which is only used by the battle page. Used to separate battle mechanics from page asset loading, since the code is pretty big. Global variable "B" refers to the active battle object. |
| Asset | Variable | - | Base class for most asset types. Adding features such as UUID generation, clone, get, search, insert |
| Character | data | Asset | A character, including NPCs and PCs. It should be noted that Game.player is not the same as the character used in battles, to prevent battles and DMs from permanently affecting your save data. |
| Armor | data | Asset | Armor worn by a character. |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

