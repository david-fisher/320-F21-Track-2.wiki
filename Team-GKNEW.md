### Team Members  

| Name | Role | Github Username |
| --- | --- | --- |
| Tara Yadav | Project Manager | tarayadav |
| Chloe Eggleston | Team Leader | nu11us |
| Sakshi Gera | Secretary | sakshigera |
| Abdul Khalil | Customer Liaison | abdulkhalil54 |
| Michael Norberg | N/A | mjnorberg |
| Guangchen Wang | Integration Liaison | GuangchenW |

---

### Rules Documentation 
#### Basic Rules

##### Miscellaneous formatting rules:

| Syntax | Explanation |
| --- | --- |
| [name] | Refers to a register of that name. |
| [_name] | Refers to the GameObject in the game state with the name property equal to that name. |

##### Register Set: rset

| Type | Set |
| --- | --- |
| Syntax | rset [registerName] to [gameObject] |
| Example | rset [currPlayer] to [_player1] <br> rset [currPlayer] to [bestPlayer] <br/> rest [currPlayer] to [player[1]]|
| Explanation | Make the register called [registerName] point to the specified [gameObject]. [gameObject] can either take a [_name] or a [name], meaning it can point to a standalone game object in the game state or copy the content of another register. Or, it can take the gameObject returned by another rule. |
| Errors | If no GameObject or register of the supplied name is found, give an error. |

##### Property Set: pset

| Type | Set |
| --- | --- |
| Syntax | pset [propertyName] in [gameObject] to [value] |
| Example | pset [money] in [currPlayer] to [100] <br> pset [score] in [_player2] to [5] <br/> pset [score] in [player[1]] to [10] |
| Explanation | Set the property called [propertyName] in [gameObject] to the [value] specified by the user. [gameObject] can either take a register or a standalone game object in the game state. Or, it can take the gameObject returned by another rule. |
| Errors | If no GameObject or register of the supplied name is found, give an error. If no property of the given property name is found, give an error. If the value supplied does not match with the property data type, give an error. |

##### Property Get: get

| Type | Get |
| --- | --- |
| Syntax | get [propertyName] from [gameObject] |
| Example | get [money] from [currPlayer] <br> get [score] from [_player3] <br/> get [money] from [player[1]] |
| Explanation | Returns the value of the property called [propertyName] from the specified [gameObject]. [gameObject] can either be a register or a stand alone game object. Or, it can take the gameObject returned by another rule. |
| Errors | If no GameObject or register of the supplied name is found, give an error. If no property of the given property name is found, give an error. |

##### Binary expression: [op]

| Type | Arithmetic/Logic |
| --- | --- |
| Syntax | [value1] [op] [value2] |
| Example | [10] [>] [5] <br> [5] [+] [10] <br/> [get [money] from [currPlayer] ] [*] [10]  <br> [get [money] from [_player1] ] [<] [get [money] from [_player2] ] <br/> [ [10] [>] [5] ] [&&] [ [7] [>] [1] ]|
| Explanation | Returns the evaluation of the expression. The operator used is chosen from a list of possible operators (+, -, *, /, >, <, =, ≤, ≥, ≠, &&, \|\|, probably via some dropdown menu in the editor). The [value] parameter would take an expression that gives a value. |
| Errors | If any of the [value] is not the correct type, give an error. |

##### Negation: negate

| Type | Logic |
| --- | --- |
| Syntax | negate [value] |
| Example | negate [ [5] [<] [10] ] <br> negate [2] <br/> |
| Explanation | Returns the negation of the boolean expression, or the negative of a number. |
| Errors | If the value is not negatable, give an error. |

##### If statement: if

| Type | Control |
| --- | --- |
| Syntax | if [condition] then [List<Node>] else [List<Node>] |
| Example | if [ [5] [=] [5] ] then [ <br> &nbsp;  rset [currPlayer] to [_player2]<br/> &nbsp;  pset [money] in [currPlayer] to [50] <br> ] else [ <br/> &nbsp;  rset [currPlayer] to [_player1] <br> ] <br/> |
| Explanation | Choose a list of rules to execute based on the evaluation of the condition. |

##### While statement: while

| Type | Control |
| --- | --- |
| Syntax | while [condition] do [List<Node>] |
| Example | while [ [5] [=] [5] ] do [ <br> &nbsp;  rset [currPlayer] to [_player2] <br/> &nbsp;  pset [money] in [currPlayer] to [50] <br> ] <br/> (this will never stop) |
| Explanation | Execute a list of rules when a condition evaluates to true. |

#### Special Rules

##### Get a tile:

| Type | Special Get |
| --- | --- |
| Syntax | tile [i] |
| Example | tile[0] |
| Explanation | Returns the tile indexed by [i]. |
| Errors | If there is no tile of index [i], give an error. |

##### Move to tile:

| Type | Move |
| --- | --- |
| Syntax | move [gameObject] to [tile] |
| Example | move [currPlayer] to [tile[10]] <br> move [player[1]] to [tile[10]] <br/> |
| Explanation | Set the currTile of the [gameObject] to the specified [tile], while also move the [gameObject] to the list of objects on the tile. |
| Errors | If [tile] does not exist, give an error. |

##### Move by steps:

| Type | Move |
| --- | --- |
| Syntax | move [gameObject] by [step] |
| Example | move [_gamepiece01] by [5] <br> move [get_gamepiece [0] from [currPlayer]] by [2] <br/> |
| Explanation | Move the [gameObject] by the specified number of tiles starting from the currentTile it is on. If it encounters multiple connections, ask Minjex to prompt the player to choose one before moving on. If the last tile is reached before moving all the steps, stop at the last tile. Returns the tile that the player ended up landing on. |
| Errors | If the [gameObject] is not currently on a tile, give an error. |

##### Get a player by index: 

| Type | Special Get |
| --- | --- |
| Syntax | player[i] |
| Example | player[0] |
| Explanation | Returns the player indexed by [i].  |
| Errors | If there is no player of index [i], give an error. |

##### Next player:

| Type | Special Get |
| --- | --- |
| Syntax | nextPlayer[] |
| Example | rset [currPlayer] to [nextPlayer[] ] |
| Explanation | Returns the nextPlayer in the list of players based on the current player. |
| Errors | None |

##### Invoke:

| Type | Special Get |
| --- | --- |
| Syntax | Invoke[eventName] |
| Example | Invoke[get [event] from [tile[3] ] ] |
| Explanation | Interpret an event with the specified event name. |
| Errors | If there is no event with the name, give an error. |

##### Get Gamepiece From Player:

| Type | Special Get |
| --- | --- |
| Syntax | get_gamepiece [i] from [player] |
| Example | get_gamepiece [0] from [currPlayer] <br> get_gamepiece [0] from [player[1]] <br/> |
| Explanation | Returns the ith game piece from the specified player. |
| Errors | If the player does not exist, or if the index for the game piece is out of bound, return an error. |

##### Get Gamepiece From Player:

| Type | Special Get |
| --- | --- |
| Syntax | get_gamepiece [i] from [player] |
| Example | get_gamepiece [0] from [currPlayer] <br> get_gamepiece [0] from [player[1]] <br/> |
| Explanation | Returns the ith game piece from the specified player. |
| Errors | If the player does not exist, or if the index for the game piece is out of bound, return an error. |

##### Put Object in Player Inventory:

| Type | Special Get |
| --- | --- |
| Syntax | put [gameobject] into [player] inventory |
| Example | put [draw [top] from [_deck01]] into [player[1]] inventory |
| Explanation | Put a gameobject into the inventory of the specified player. |
| Errors | If the player specified does not exist, give an error. |

##### Get Last Used Object of Player:

| Type | Special Get |
| --- | --- |
| Syntax | get_last_used from [player] |
| Example | get_last_used from [player[1]] |
| Explanation | Return the last used object in the inventory by the player. |
| Errors | If the player does not exist, give an error. |

#### GameObject Actions

##### Draw from deck: 

| Type | Special Get |
| --- | --- |
| Syntax | draw [placement] from [deck] |
| Example | draw [top] from [_deck1]  <br> draw [random] from [_deck1] <br/> |
| Explanation | Draw from a deck. Possible options are “top,” “bottom,” and “random.” Puts the card in the specified player’s inventory.  |
| Errors | If player or deck does not exist, give an error |

##### Put in deck: 

| Type | Special Command |
| --- | --- |
| Syntax | put [card] into [placement] of [deck] |
| Example | put [card1] into [top] of [_deck1] |
| Explanation | Put a card into the deck. Possible options are “top,” “bottom,” and “random.”  |
| Errors | If the card or deck does not exist, give an error. |

##### Shuffle deck:

| Type | Special Command |
| --- | --- |
| Syntax | shuffle [deck] |
| Example | shuffle [_deck1] |
| Explanation | shuffle a deck.  |
| Errors | If the deck does not exist, give an error. |

##### Use die/spinner:

| Type | Special Command |
| --- | --- |
| Syntax | use [die/spinner] |
| Example | use [_die1] |
| Explanation | Roll the die or spin a spinner. If it is a die, return an integer. If it is a spinner, return a category gameobject.  |
| Errors | If the die or spinner does not exist, give an error. |
