TSconfig 에서도 Es 로 transpliling 을 해주는데

babel 은 transplie 뿐만 아니라 polyfill 까지해주기 때문에 

tsc vs 바벨 트랜스파일러 둘 중 하나를 쓰면 되지 않나?

→ tsc가 타입스크립트가 tsconfig에 명시된 타겟버전(es6)으로 바꿔주고, 바벨이 이를 다시 낮은 버전의 브라우저까지 지원하는 코드로 바꿔줌

[https://typescript-kr.github.io/pages/tutorials/babel-with-typescript.html](https://typescript-kr.github.io/pages/tutorials/babel-with-typescript.html)

[https://ui.toast.com/weekly-pick/ko_20181220](https://ui.toast.com/weekly-pick/ko_20181220)