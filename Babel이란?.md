* ES6 문법을 ES5로 변환시켜주는 패키지.

* 자동으로 ES5로 변환된 .js파일을 생성해준다.

* npm을 통해서 설치가 가능

  cd test-babel

  npm init

  npm install babel-cli babel-core --save-dev

  (babel-cli는 터미널 명령어를 이용해서 바벨을 실행시키는 역할을 한다. 대부분의 기능은 babel-core에 들어있다.)

  npm install babel-preset-es2015 --save-dev

  (바벨은 ES5 이외에도 다른 문법으로 변환시켜주는 역할을 하는데 babel-preset-es2015를 설치하면 ES2015문법으로 변환시켜준다.)


* --save-dev 옵션으로 설치하는 이유는? 다른 프로젝트에 의존성을 해치지 않기 위함


자세한 내용은 https://babeljs.io/ 를 참고