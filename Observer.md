#Index
1. [Role of Observer](#1장)
2. [Structure](#2장)
    * html file
    * javascript files
3. [How to use this code](#3장)
    * How to add new functions
    * How to modify existing functions

<!--link is not working now-->


##Role of Observer <a id="1장"></a>

Observer는 [Server](https://github.com/HyOsori/battle.ai/wiki/Server)로부터 `Player`와 게임에 대한 정보를 받아 `Web Browser`에 표시함으로써 사용자가 게임의 진행상황을 관전할 수 있도록 하는 서비스를 제공한다.



##Structure <a id="2장"></a>

Observer를 담당하는 file 및 directory는 다음과 같다.
~~~
battle.ai
|
+---static
|   |   main.js
|   |    
|   +---_base        
|   |       basicFunction.js
|   |       setting.js
|   |       lobby.js
|   |       gameBoard.js
|   |       gameResult.js
|   |  
|   +---_plugin
|   |       plugin files
|   |       ...
|   |
|   \---examples
|       |
|       +---baskin
|       |   \---게임에 따라 추가로 필요한 files...
|       +---omok
|       |   \---...
|       +---othello
|       |   \---...
|       \---pixels
|           \---...
|
\---templates
        index.html
~~~

###html file

현재 html file은 `index.html` 단 하나만 존재한다.

`index.html` : css, javascript file을 연결하고 각 페이지에 사용되는 element를 묶어 배치한다.

~~~html
<html>
    <head> css files... </head>
    <body>
        <div id="id_lobby" class="class_page class_lobby" ...>
        <div id="id_gameBoard" class="class_page class_gameBoard" ...>
        <div id="id_gameResult" class="class_page class_gameResult" ...>
        
        <script ...
            JS plugin files
            JS files in base directory
            JS files in game example
                -lobby, gameBoard, gameResult
                -setting
            main JS file                        />
    </body>
</html>
~~~

> overriding과 load되는 순서를 위해 위의 순서대로 JS file을 연결한다.


###javascript files

`basicFunction.js` : 다른 JS file에서 공통적으로 사용될 수 있는 function을 정의한다.<br>

`lobby.js` : lobby page에서 사용되는 function을 정의한다.<br>

`gameBoard.js` : gameBoard page에서 사용되는 function을 정의한다.<br>

`gameResult.js` : gameResult page에서 사용되는 function을 정의한다.<br>

`setting.js` : title, match_cnt, [protocol](https://github.com/HyOsori/battle.ai/wiki/Overall-Description-about-implementation#with-observer) 등의 게임 단위로 달라질 수 있는 값을 설정한다.<br>

`main.js` : web socket 연결을 관리한다.<br>



##How to use this code <a id="3장"></a>
