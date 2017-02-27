


1. What is Server?
2. What Design Principles Underlie Server?


## What is Server?

 Server는 게임 프로토콜 통신을 담당한다. 
 Front에는 observer들과 접속한 player들에 대한 정보를 전달한다. Player들이 매칭될 경우, 게임을 실행하고, 게임에 관한 정보로 구성된 Room을 생성한다. 게임 실행 중에는, GameBase와 player간의 게임 정보를 송수신한다. 이때, 알맞은 프로토콜 메세지를 전달하는지 검사한다. 게임 전반적인 실행을 담당하는 부분이다.


## What Design Principles Underlie Server?

overall description

Player 간 AI 대전은 TCP connection 을 통해 이루어진다. 이 게임 내용에 대해서는 websocket 을 통해 client 에 전송 되며 webpage 에서 볼 수 있다.

* playerhandler
* gamehandler
* observerhandler
* webpagehandler

1. playerhandler

 player 의 TCP connection 연결 및 name 설정을 해주는 부분이다.

`handle_stream`

player가 서버에 접속하면 실행되는 부분. 콜백에 의해 __accept_handler 호출하며, player의 스트림 정보를 넘겨준다.

`__accept_handler`

player의 스트림 정보를 받아 Player객체를 생성한 후, 해당 player를 player 리스트에 추가한다. attendee에게 추가된 player 정보를 뿌려준다. 실패할 경우, 실패 메세지를 전송한다. 


`_on_close`

player의 스트림이 종료될 경우 실행된다. player_list에서 해당 player를 pop하고 attendee에게 알린다.

2. gamehandler

 게임 실행에 필요한 인스턴스들을 모두 포함한 클래스. 

`run`

`_play_handler`

`request_ready`

`on_init_game`

`find_player_by_pid`

`request`

`notify`

`on_end`

`handle_game_end`

`destroy_room`

`delay_action`

3. observerhandler

`initialize`

`open`

`on_message`

`on_close`

`check_origin`

`_response_user_list`

`_response_match`





 
