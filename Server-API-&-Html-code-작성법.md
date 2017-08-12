# How to develop web frontend

* [html code 작성법](#chapter1)
* [Server API](#chapter2)

sample directory에 있는 파일들을 참고하면서 보면 도움 될 것이다.

python이 web page를 어떻게 rendering 해주는가?

## <a name="chapter1">html code 작성법</a>

### base.html

tornado 에서는 모든 웹 페이지의 틀이 되는 html 문서를 작성하고 해당 문서의 필요한 부분에 추가적으로 코드를 넣는 방식으로 web page를 개발 할 수 있다.

밑의 예시 코드를 보면서 하나하나 알아보자
```html 
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <!--css code-->
    {% block head %}{% end %}

</head>
<body>

<div id="body"> {% block body %}{% end %} </div>

<!--script code-->
{% block bottom %} {% end %}
</body>
</html>

```

여기서 `{% block head %}{% end %}`, `{% block body %}{% end %}`, `{% block bottom %}{% end %}`, 와 같은 html 문법과 맞지 않는 코드들을 볼 수 있다.

이렇게 써도 돌아가는 이유는 tornado 에서 이렇게 짜놓을 곳에 앞으로 우리가 써넣을 html code를 넣어서 변환해주기 때문이다.

앞서 말했던 block은 필요하다면 여러개를 만들 수 있으며 block 으로 표시된 곳에 코드를 넣는 방법은 다음과 같다.


### login.html

```html
{% extends "base.html" %}

{% block body %}
<form action="/auth/login" method="POST">
  Email: <input name="email" type="text"><br>
  Password: <input name="password" type="password"><br>
  Password confirm <input name="password_confirm" type="password"><br>

  <input type="submit">
</form>
{% end %}

{% block bottom %}
<p>LICENSE</p><br>
<p>OPEN SOURCE</p><br>
<p>GITHUB LINK</p><br>
{% end %}
```

1) 위와 같이 공통으로 사용할 base.html 을 만든다.
2) base.html 을 기반으로 더 추가 하고 싶은게 있다면 바로 위에 있는 login.html 과 같이 파일을 만든다.
3) base.html 을 기반으로 하겠다음은 `{% extends "base.html" %}` 이라는 걸 넣으면 된다.
4) base.html 에서 `{% block ??? %} {% block end %}` 라고 표시한 부분에 원하는 code를 넣고 싶다면 위의 login.html 처럼 `{ block ??? %}` 와 {% block end %}` 사이에 code를 작성한다.
5) code 를 작성한 후 tornado web server 를 실행해서 login.html 의 rendering 된 결과를 확인해보자
6) block 부분이 내가 작성한 코드로 채워져서 잘 rendering 되었을 것이다.

#### login.html을 rendering 한 결과

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <!--css code-->
    {% block head %}{% end %}

</head>
<body>

<div id="body"> 
<form action="/auth/login" method="POST">
  Email: <input name="email" type="text"><br>
  Password: <input name="password" type="password"><br>
  Password confirm <input name="password_confirm" type="password"><br>

  <input type="submit">
</form>
</div>

<!--script code-->
<p>LICENSE</p><br>
<p>OPEN SOURCE</p><br>
<p>GITHUB LINK</p><br>
</body>
</html>
```

### web page code 작성시 알아야 될 점

tornado는 webpage를 작성된 그대로 뿌려주는게 아니고 server 에서 한번 처리해서 뿌려주는 방식이기 때문에 server 에서 제공하는 변수 및 function 을 활용할 수 있다.

현재는 내가 별로 아는게 없어서 제공 되는게 몇개 없다. ㅠㅠ

#### 사용 방법

`{{ }}` 안에 python에서 변수 호출 하듯 쓰면된다.

```python
handler.settings = { "title": "Battle.AI" }

class User(object):
    def __init__(self):
        self.name = None
        self.password = None

current_user = User()
```

실제 code 에서는 어떻게 부르는지 보자

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>{{ handler.settings["title"] }}</title>
    <link rel="alternate" href="/feed" type="application/atom+xml" title="{{ handler.settings['title'] }}">
    <!--css code-->
    {% block head %}{% end %}
</head>
<body>
<div id="header">
    <a>{{ handler.settings["title"] }}</a>

    {% if current_user %}
    <p>{{ current_user.name }}</p>
    {% else %}
    <form action="/auth/sign_in" method="POST">
        <input name="email" type="text">
        <input name="password" type="password">
        <input type="submit">
    </form>
    {% end %}
</div>

<div id="body">{% block body %}{% end %}</div>
<div id="footer">{%block footer %}{% end %}</div>

<!--script code-->
{% block bottom %}{% end %}
</body>
</html>
```

다음과 같이 code 를 작성하면 `{{ handle.settings["title" }}` 자리에는 "Battle.ai" 라는 string이 들어가 있고 {{ current_user.name }} 하면 해당 user의 name variable 이 들어가 있다. 

위에서 본 `{% if current_user %}` 처럼 `{% %}`를 사용하면 python 문법을 사용할 수 있다.

더 많이 내용은 [Tornado Docs](http://www.tornadoweb.org/en/stable/template.html) 를 참고 하면 알 수 있다.


## <a name="chapter2">Server API</a>
* SignIn
* SignUp
* 
* [Websocket을 이용한 통신](https://github.com/HyOsori/battle.ai/wiki/Websocket-Protocol)

## Login Page

### SignUp

***POST***

`/auth/signup`

`{ "name": (user_name), "password": (user_password) }`

    * username: (string)
    * user_password: (string)

### SignIn

***POST***

`/auth/signin`

`{ "name": (user_name), "password": (user_password) }`

    * username: (string)
    * user_password: (string)

## Lobby Page

***POST***

`/lobby/game/request`

    * request user match: `{"type": "user", "players": [(string), (string)]
    * request play gamelog: `{"type": "gamelog", "_id": (string)}`


***Web socket***

`/lobby/websocket`

### game log
```javascript
// game log
{"_id": (string), "game_result": (not yet ...), "players": [(string)]}
```

* game log data init

    * send to server: `{"msg": "gamelog", "msg_type": "init"}`
    * receive from server: `{"msg": "gamelog", "msg_type": "init", "data": []}`

* when game log is added

    * receive from server: `{"msg": "gamelog", "msg_type": "add", "data": (gamelog)}`

### Chat
```javascript
// chat
{"name": (string), "date": (long), "message": (string)}
```


* send your chat

    * send to server: `{"msg": "chat", "msg_type": "send", "data": (chat)}`

* receive other's chat

    * receive from server: `{"msg": "chat", "msg_type": "receive", "data": (chat)}`

### User

* user data init
    * send to server: `{"msg": "user", "msg_type": "init"}`
    * receive from server: `{"msg": "user", "msg_type": "init", "data": [(string)]}`

* user data added
    * receive from server: `{"msg": "user", "msg_type": "add", "data": (string)}`


## Game Page

* request match

    * send to server: `{"msg": "gamehandler", "msg_type": "match", "data": (match_object)}`
    ```
    // match object
    {"type": "user", "players": [(string)]}
    {"type": "gamelog", "_id": (string)}
    ```

* receive response for matching

    * receive from server: `{}`

* receive game status

    * receive from server: `{}`



