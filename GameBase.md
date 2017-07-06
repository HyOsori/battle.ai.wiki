**1. structure**
---


* gamebase
 * game
     + TurnGameLogic.py
     + Phase.py 
  * client
     + AIParser.py
     + Client.py

#### Directory
* gamebase: AI대전을 위해 directory 제공  
* game: game을 진행하는데 관련된 class 제공
* client: 서버와 관련된 class 제공 

#### Class
1. __TurnGameLogic__: It has the basic API that a person who develops an AI game should use.  
2. __Phase__:  states of the game. communicating with the server and show appropriate responses. It should be managed by TurnGameLogic.  
3. __AIParser__:  Implementation of artificial intelligence. You need to be prepared for each message to know what the client does when receiving a message.
The parsing_data function should return the appropriate return value according to msg_type.  
4.__client__: Player creates own AIParser, registers and runs client. class connects to server and executes routines for AI games. If you do not need to implement inheritance, create one instance and run it.


**2. class function**
---
#### * 1. TurnGameLogic
사용자는 TurnGameLogic을 상속받아 게임을 관리한다.

>def init(self, game_server):
게임에 사용될 변수를 초기화한다.
    
>def on_ready(self, player_list):
서버에 접속한 사용자를 list에 추가하고,
게임에 필요한 데이터를 on_init_game으로 보낸다.

>def on_start(self):
게임 Phase를 등록하고,
등록한 Phase의 on_start를 호출한다.

>def on_action(self, pid, dict_data):
등록한 Phase의 do_action를 호출한다.

>def change_phase(self, index):
현재 Phase의 on_end를 호출, 다음 Phase의 on_start를 호출한다.

>def change_turn(self, index=None):
turn을 바꿔준다

>def now_turn(self):
return: now_turn player

>def request(self, pid, message_type, dict_data):
해당 유저에게 message_type와 부가정보 dict_data에 맞는 반환을 요청한다.

>def end(self, error_code,result_list=None):
send server "logic_server end"

>def get_shared_dict(self):
return self._shared_dict

>def get_player_list(self):
return self._player_list

>def notify(self, message_type, dict_data):
Send Data to Observer

### * 2. Phase
게임의 현 상태를 나타낸다

>init
어떤 게임의 phase인지 설정한다.

>on_start
게임에 필요한 데이터를 TurnGameLogic의 on_start로
호출받아 초기화한다.

>do_action
사용자의 AI결과값으로 게임을 진행한다.

>change_phase
등록한 phase중 원하는 phase로 바꾼다.

>change_turn
사용자 순서를 바꾼다. (번갈아 가면서 진행)

>now_turn
현재 순서인 player를 리턴한다.

>request
서버에 정보를 전달한다.

>end
서버에 게임이 종료되었다고 전달한다.
에러 발생시 error_code를 함께 전송한다.

>get_shared_dict
TurnGameLogic에서 초기화한 변수를 Phase로 가져와서 초기화하기 위한 함수.

>get_player_list
서버에서 게임에 접속한 player를 불러온다.

>notify
서버에게 observer에게 데이터를 전달하라고 요청한다.

### * 3. 
this

### * 4. 
this
