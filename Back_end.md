

## GameLogic
 게임 프로토콜을 정의하고 있는 부분. 게임을 진행한다. 
 주요 기능은 게임판의 시작과 종료 실행, 플레이어가 보내는 게임의 액션을 받아 유효성을 검사하는 것이다. 

* void onStart(pid[])

 최초 게임판을 생성. 턴 순서가 정해진 pid배열을 parameter로 받는다. 초기에 배열 순서대로 게임을 진행.


* bool onAction(pid, dict())

 request가 적합한 메세지 타입을 받았을 경우 GameServer에서 호출한다.
 플레이어의 액션이 유효한지(valid), 유효하지 않은지(invalid) 판별 후 결과에 따라 boolean값을 리턴한다.


* void onError(pid)

 onAction에서 유효하지 않다는 결과를 받았을 경우 호출된다. onError 호출 시 해당 플레이어는 패배한다.


* void onEnd()

 해당 게임판을 종료한다.




## GameServer
 플레이어와 GameLogic에 정보를 전달하는 서버. 게임 로그도 저장할 예정.


*  void request(pid, messageType, dict())

 GameLogic에서 호출하는 함수. 해당 pid 플레이어에게 어떤 액션을 취할 것인지 요청을 보낸다. 
 반환되는 messageType에 따라 적합한 액션인지 검사한다. 
 실시간 게임판의 정보를 dictionary로 전달한다.
 onEnd() 실행 후 게임의 승패 결과도 알린다.

 