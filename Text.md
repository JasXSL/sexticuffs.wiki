Text is an ES6 class which contains an ability or punishment text and some data about a text.

Text contains the following params:

| Name | Type | Explanation |
| --- | --- | --- |
| ait | Array | An array of Text.AIT tags. Used for AI chat. See the bottom of the page for a full list. |
| conditions | Array | An array of Condition objects, that decide when this text can show up or not. |
| text | str | The actual text |
| sound | str | A sound ID to play when the text triggers |
| important | bool | If important texts pass conditions in a text search, they will take precedence over any non-important texts |
| debug | bool | Outputs verbose about why the text failed or succeeded each scan. |
| a_turntags | Array | Sets a temporary turn tag on the attacker which is wiped at the start of their turn. Can be useful for chained texts, but is not commonly used |
| v_turntags | Array | Same as above but for the victim. |




