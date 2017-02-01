
# Overall Description about implementation

* [Protocol] (#protocol)






## protocol

### protocol with player and gamelogic

Game running sequence diagram


[[/img/GameSeqDiagram.png|alt=Test]]

#### with player

flow 1, 3
```
{ "msg": "game_handler", "msg_type": "ready", "data": {} }
```

flow 2, 4
```
{ "msg": "game_handler", "msg_type": "ready", "data": { "response": "OK" } }
```

flow 7, 8, 11, 12
```
{ "msg": "game_data", "msg_type": (game_dependent_msg_type), "data": (game_dependent_data) }
```


#### with gamelogic

* `on_start`

At starting game, call `on_start` function. it have argument, player's id list.
```python
on_start([player1_id, player2_id, player3_id, ... ])
```

* `on_action`

When any player do action in its turn, call `on_action` function. it have arguments, current played one and game dependent data
```
on_action(player's id, (game_dependent_data))
```

* `on_end`

`on_end` is called by gamelogic. it is called when the game is over. it passes arguments, is_valid_end(boolean) and game_result message
```
def on_end(self, is_valid_end, (game_dependent_result)):
    ...
    pass
```