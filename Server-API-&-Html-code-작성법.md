# How to develop web frontend

sample directory에 있는 파일들을 참고하면서 보면 도움 될 것이다.

python이 web page를 어떻게 rendering 해주는가?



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

