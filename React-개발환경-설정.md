## Nodejs 설치

lts버전으로 설치하며 npm은 자동으로 설치된다.

설치 후 npm은 최신버전으로 업데이트하는 것이 npm_modules 설치 시 효율적이다.<br>
(기존에는 nested 설치방식으로 업데이트 하면 설치파일이 매우 적어져 편리하다.)

<pre>
npm install -g npm
</pre>

nodejs는 javascript 런타임으로 서버사이드뿐만 아니라 윈도우 프로그램까지 작성이 가능하다.<br>
(atom 또한 Nodejs로 작성된 프로그램)



## webpack 설치

webpack은 모듈 번들러이다.<br>
개발을 진행하며 다양한 모듈의 사용을 할 수 있도록 해준다.<br>
분할 작업된 자바스크립트 파일들을 하나로 합쳐서 배포를 가능하게 한다.<br>
또한 webpack-dev-server를 통해 정적파일에 접근 할 수 있는 웹 서버를 사용할 수 있다. 

<pre>
sudo npm install -g webpack
</pre>

mac에서 webpack 설치 시에는 권한 문제로 sudo를 사용하여 설치하여야 한다.<br>
(글로벌로 설치하는 것이 프로젝트 별 설정이 필요 없기에 편리하다.)
