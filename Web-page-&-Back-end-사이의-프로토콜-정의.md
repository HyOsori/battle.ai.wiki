v1.0.0  
JSON 사용  

##Web page -> Back end  
* [ Request User List ]  
`{"msg": "request_user_list"}`
>
이 패킷을 받으면 서버는 이 관전자를 관전자 리스트에 추가해야 한다.  
관전자 리스트에 있는 관전자에게는 실시간으로 현재 대기중인 AI client 정보를 보내줘야 한다.  
websocket connection이 끊어지거나, Response Match를 관전자에게 돌려준 이후 관전자 리스트에서 이 관전자를 제거해야 한다.  
(게임을 관전중인 관전자는 대기중인 AI client 정보를 원치 않는다.)  
(패킷명을 request_join_lobby 따위로 바꾸는 것이 나을지도. 논의해보자.)  

* [ Request Match ]  
`{"msg": "request_match", "users": ["hyunseokoh", "seungminshin"]}`

##Back end -> Web Page
* [ Response User List ]  
`{"msg": "response_user_list", "users": ["junsulim", "jaeeunkim"]}`

* [ Notice User Added ]  
`{"msg": "notice_user_added", "user": "eunjijung"}`

* [ Notice User Removed ]  
`{"msg": "notice_user_removed", "user": "jaeeunkim"}`

* [ Response Match ]  
`{"msg": "response_match", "error": 0, "users": ["hyunseokoh", "seungminshin"] }`  
`{"msg": "response_match", "error": 1}`  
error code - 0: 성공, 1: 실패

* [ Send Game Data ]  
`{"msg": "game_data", "game_data": (Data) }`


##흐름도
```
Web page                     Back end                     AI Client
   |                             |                             |
   |                             |                             |
   | ---- Request User List ---> |                             |
   | <--- Response User List --- |                             |
   |                             |                             |
   |                             |                             |
   |                             | <-------- Connect --------- |
   | <--- Notice User Added ---- |                             |
   |                             |                             |
   |                             |                             |
   |                             | <------- Disconnect ------- |
   | <-- Notice User Removed --- |                             |
   |                             |                             |
   |                             |                             |
   | ------ Request Match -----> |                             |
   |                             | --- Request Game Start ---> |
   |                             | <-- Response Game Start --- |
   | <----- Response Match ----- |                             |
   |                             |                             |
   |                             |                             |
   |                             | --- Request Game Data ----> |
   |                             |                             |
   |                             | <-- Response Game Data ---- |
   |                             |                             |
   | <----- Send Game Data ----- |                             |
   |                             |                             |
   |             '''             |                             |
   |                             |                             |
```