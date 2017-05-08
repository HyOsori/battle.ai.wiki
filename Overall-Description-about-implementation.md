
# Overall Description about implementation

* [Protocol] (#protocol)






## protocol

### protocol with player and gamelogic

Game running sequence diagram


[[/img/game_seq_diagram.jpg|alt=Test]]

#### with player

flow 2, 4
```
{ "msg": "game_handler", "msg_type": "ready", "data": (game_dependent_data) }
```

flow 3, 5
```
{ "msg": "game_handler", "msg_type": "ready", "data": { "response": (response) } }
```
> response: "OK" or "NO"

flow 8, 9, 12, 13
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

* `on_init_game`

This function is for dude. when dude call this function. server ask clients that "are you ready?"
```python
on_init_game({player1_id: (initial_game_data), player2_id: (initial_game_data)})
```

> dictionary argument is passed. Using this arguments, server send clients ready or not

* `on_start`

After all players return ready, when execute function `on_start`. this function is start point for game loop.
```python
on_start()
```

* `on_action`

When any player do action in its turn, call `on_action` function. it has arguments, current played one and game dependent data
```
on_action(player's id, (game_dependent_data))
```

* `on_end`

`on_end` is called by dude. it is called when the game is over.
```
on_end(self, error_code, (game_dependent_result)):
```
> **IMPORTANT**: error code classification

```javascript
> *normal_end*: 0
```

```javascript
> *ai logic error*: { (customized by game_builder, it started from 100 ~ 199 ) }
 # set local game variable
 - 101: "init_variable"
 - 102: "set_init_dict_using_init_variable"
 - 103: "set_shared_dict_to_send_other_phase"
 - 104: "get_shared_dict"
 - 105: "change_phase"
 - 106: "change_turn"
 - 107: "validate_player"

 # parsing server dependent data
 - 130: "get_player_list"
 - 131: "get_game_dict_data"

 # request_server
 - 160: "on_init_game"
 - 161: "notify_to_observer"
 - 162: "request_to_server"

 # user_define_error
 - 180: "user_game_error"
```

```javascript
> *socket error*: { 200: "connection_lost", 201: "time_out" }
```

```javascript
> *wrong message*: { 300: "not_json_data", 301: "message_type_error" }
```

```javascript
> *unexpected error*: 400
```

* `request`

`request` is call dude.
```
request(player_id, (game_dependent_msg_type), (game_dependent_data))
```

#### with observer

( ready -> on_game -> end )

* ready(between flow 5 and 6) and end(after flow 14)
```python
# ready
{ "msg": "game_handler", "msg_type": "ready", "data": (game_dependent_data) }

# end
{ "msg": "game_handler", "msg_type": "end", "data" (game_dependent_result) }
```

* on game
```python
{ "msg": "game_data", "msg_type": (game_dependent_type), "data": (game_dependent_data) }
```


