##1. directory

/gamebase
>/client
>>* AIParser.py
>>* Client.py

>/game
>>* Phase.py
>>* TurnGameLogic.py

##2. implements structure
###* gamebase
this directory include client, game folder.

###* client
this part works for connecting socket server.

###* game
this part works for playing game

##3. implements source
###* AIParser.py
Implementation of artificial intelligence. You need to be prepared for each message to know what the client does when receiving a message.
The parsing_data function should return the appropriate return value according to msg_type.

###* Phase.py
states of the game. communicating with the server and show appropriate responses. It should be managed by TurnGameLogic.

###* Client.py
Player creates own AIParser, registers and runs client. class connects to server and executes routines for AI games. If you do not need to implement inheritance, create one instance and run it.

###* TurnGameLogic.py
It has the basic API that a person who develops an AI game should use.



