
# Overall Description about implementation

* [Protocol] (#protocol)






## protocol

### protocol with player and gamelogic

Game running sequence diagram


[[/img/game_seq_diagram.jpg|alt=Test]]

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

* `on_ready`

Before game start, call `on_ready` function. this function ask clients "are you ready"
```python
on_ready([player1_id, player2_id, player3_id, ... ])
```
> callback function

* `request_ready

This function is for dude. when dude call this function. server ask clients that "are you ready?"
```python
request_ready({player1_id: (initial_game_data), player2_id: (initial_game_data)})
```

> dictinary argument is passed. Using this arguments, server send clients ready or not

* `on_start`

After all players return ready, when execute function `on_start`. this function is start point for game loop.
```python
on_start()
```

* `on_action`

When any player do action in its turn, call `on_action` function. it have arguments, current played one and game dependent data
```
on_action(player's id, (game_dependent_data))
```

* `on_end`

`on_end` is called by dude. it is called when the game is over. it passes arguments, is_valid_end(boolean) and game_result message
```
on_end(self, is_valid_end, (game_dependent_result)):
```
