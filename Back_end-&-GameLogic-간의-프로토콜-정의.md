
## Client & Server Protocol

* [Client -> Server Connection]

 `{"msg" : "user_info", "msg_type" : "init", "user_data" : {"username" : user_id}}`

* [Server -> Client Ready Check]

 `{"msg" : "game_handler", "msg_type" : "ready", "data" : {}}`

* [Server -> Client Request]

 `{"msg":"game_data", "msg_type" : msg_type, "game_data" : game_data}`

* [Client -> Server Response]

 `{"msg" : "game_data", "game_data" : game_data, "msg_type" : "on_turn"}`

* [Normal End]

 `{"msg" : "game_data", "msg_type" : round_result, "game_data" : game_data}`
 
## Server&GameLogic Protocol

* [GameLogic -> Server Request]

 `msg_type, game_data`

* [Server -> GameLogic onAction]

 `game_data`

* [Normal End]

 `is_valid_end, game_data, error_msg`


## Server&Web Protocol

* [Server->Web Ready check]

 `{"msg" : "game_handler", "msg_type" : "ready", "data" : {"response" : "OK", "players" : [...]}}`
