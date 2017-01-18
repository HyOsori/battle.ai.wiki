


1. What is Server?
2. What Design Principles Underlie Server?


## What is Server?

 Server는 게임 프로토콜 통신을 담당한다. 
 Front에는 observer들과 접속한 player들에 대한 정보를 전달한다. Player들이 매칭될 경우, 게임을 실행하고, 게임에 관한 정보로 구성된 Room을 생성한다. 게임 실행 중에는, GameBase와 player간의 게임 정보를 송수신한다. 이때, 알맞은 프로토콜 메세지를 전달하는지 검사한다. 게임 전반적인 실행을 담당하는 부분이다.


## What Design Principles Underlie Server?

 
