#Index
1. [Role of Observer](#RoleofObserver)
2. [Structure](#Structure)
    * html file
    * javascript files
        * main file
        * page files
        * setting file
3. [How to use this code](#HowToUseThisCode)
    * How to add new functions
    * How to modify existing functions



##Role of Observer <a id="RoleOfObserver"></a>

Observer는 [Server](https://github.com/HyOsori/battle.ai/wiki/Server)로부터 `Player`와 게임에 대한 정보를 받아 `Web Browser`에 표시함으로써 사용자가 게임의 진행상황을 관전할 수 있도록 하는 서비스를 제공한다.



##Structure <a id="Structure"></a>

Observer를 담당하는 file 및 directory는 다음과 같다.
~~~
static/
    _base/
        -basicFunction.js
        -setting.js
        -lobby.js
        -gameBoard.js
        -gameResult.js
        
    _plugin/
        -plugin files...
        
    examples/
        baskin/
            -게임에 따라 추가로 필요한 files...  
        omok/
        othello/
        pixels/
        
    main.js

templates/
    -index.html
~~~


###html file
`index.html`

###javascript files
`basicFunction.js`<br>
`lobby.js`<br>
`gameBoard.js`<br>
`gameResult.js`<br>
`setting.js`<br>
`main.js`<br>

##How to use this code <a id="HowToUseThisCode"></a>
