# 🙋‍♀️ 컨벤션(Convention)

<br/>

## ✊ 규칙
<details>
  <summary>규칙</summary>
<br/>

- **모듈 scss 파일은 파일명 앞에 _붙이기❗**
- **이벤트 핸들러(addEventListner)를 HTML에서 직접 사용하지 않기❌**
    (ex. <button **onclick=”handle”**> … </button> **❌**)
- 모든 파일엔 **중간 다리**를 거쳐야 한다. (import, export)
(바로 파일에 넣기❌)
- HTML의 attribute 속성 부여 시 쌍따옴표(””) 사용하기

</details>

<br/>

## 💻 Git
<details>
  <summary>Git</summary>
<br/>

**Git Commit**
**커밋 메세지 + 이슈번호**
- 🎉 init: 초기 설정
- 🎨 feat: 기능 추가, 변경
- 🔥 remove : 파일이나 코드 삭제
- 🐛 fix: 버그, 오류 수정
- 📝 docs: [readme.md](http://readme.md/), json 파일 등 수정, 라이브러리 설치 (문서 관련, 코드 수정 없음)
- 💄 style: CSS 등 사용자 UI 디자인 변경 (제품 코드 수정 발생, 코드 형식, 정렬, 주석 등의 변경)
- ♻️ refactor: 코드 리팩토링
- 🧪 test: 테스트 코드 추가, 삭제, 변경 등 (코드 수정 없음, 테스트 코드에 관련된 모든 변경에 해당)
- 🐎 ci: npm 모듈 설치 등
- 🐳 chore: 패키지 매니저 설정할 경우, etc 등

- ex ) 어떤 파일을 삭제했을 때 -> `🔥 remove : 로그인페이지 파일 삭제`

<br/>

커밋
```jsx
type: Subject -> 제목  
(빈줄)  
body(Optional) -> 본문  
(빈줄)  
footer(생략 가능) -> 꼬리말
```

<br/>

**Git Branch 이름**
`feature/기능`
<br/>
- ex ) 로그인 페이지를 만드는 브랜치 : feature/login
</details>

<br/><br/>

## 📑 파일
<details>
  <summary>파일 명</summary>
<br/>

**파일 명은 해당 페이지/컴포넌트 명(.확장자)으로 지정한다.**
- input 컴포넌트 제작 시 input.css, input.js
(ex. 컴포넌트 폴더 → input 폴더 → input.js, input.css)
</details>

<br/><br/>

## 😸 변수
<details>
  <summary>변수</summary>
<br/>

**변수**
- 카멜 케이스(camelCase)

<br/>

**접미사 사용**
- 변수의 역할을 명확히 하기 위해 프리픽스나 접미사를 사용한다.
    - `is`로 시작하는 변수는 불리언 값: `isActive`, `isComplete`.
    - `num`으로 시작하는 변수는 숫자 값: `numItems`, `numUsers`.
    - `str`로 시작하는 변수는 문자열: `strUsername`, `strEmail`.
    - `arr`로 시작하는 변수는 배열: `arrUsers`, `arrItems`.
    - `obj`로 시작하는 변수는 객체: `objUser`, `objConfig`.

<br/>

**상수와 생성자는 대문자**
- 상수와 생성자는 대문자를 사용한다.
</details>

<br/><br/>

## 💙 CSS
<details>
  <summary>CSS</summary>
<br/>

**BEM 방법론 적용**
[https://tensdiary.tistory.com/entry/BEM-Block-Element-Modifier-방법론-HTML-명명-규칙](https://tensdiary.tistory.com/entry/BEM-Block-Element-Modifier-%EB%B0%A9%EB%B2%95%EB%A1%A0-HTML-%EB%AA%85%EB%AA%85-%EA%B7%9C%EC%B9%99)

<br/>

**단위**
`rem` 단위 사용

<br/>

**폰트**
`CDN` 방식으로 적용
</details>


<br/><br/><br/>
