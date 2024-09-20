# 컨벤션(Convention)🙋‍♀️ 
- 클래스 작성은  BEM 방식
- 함수 / 변수 작성은 카멜 케이스
- 수치는 `rem` 으로 작업
- `px`로 작업한 수치는 후에 `rem` 으로 수정

<br/><br/>

## 공통 사항
<details>
  <summary>공통 사항</summary>
<br/>

**일관된 들여쓰기(Indentation) - 2 스페이스 사용**
```jsx
// 👎 Bad
function example() {
    console.log('Hello, world!');
}

// 👍 Good
function example() {
  console.log('Hello, world!');
}
```

<br/>

**매 함수의 매개변수는 최대 4개로 한정하도록 한다.**
```jsx
// 👎 Bad
function example(a, b, c, d, e) {
  // code
}

// 👍 Good
function example(a, b, c, d) {
  // code
}
```

<br/>

**함수는 250 라인을 넘지 않도록 한다. 단, Template 설정 시에는 이를 별도로 표기한다.**
```jsx
// 👎 Bad
function largeFunction() {
  // 300 lines of code
}

// 👍 Good
function smallerFunction() {
  // 100 lines of code
}

function anotherFunction() {
  // 150 lines of code
}
```

<br/>

**한 라인에 120자를 넘지 않는다.**
```jsx
// 👎 Bad
const example = 'This is a very long string that exceeds the maximum line length of 120 characters and should be broken into multiple lines for better readability.';

// 👍 Good
const example = 'This is a very long string that exceeds the maximum line length of 120 characters and should be ' +
  'broken into multiple lines for better readability.';
```

<br/>

**Operator 주위에 공백을 둔다. 예) a+b à a + b**
```jsx
// 👎 Bad
const sum = a+b;

// 👍 Good
const sum = a + b;
```

<br/>

**단어 주위에 공백을 둔다.**
```jsx
// 👎 Bad
if(a===b){
  // code
}

// 👍 Good
if (a === b) {
  // code
}
```

<br/>

**함수 범위 내에서 `if`, `else`, `for`단어의 앞과 뒤에 공백을 둔다.**
```jsx
// 👎 Bad
if(a===b){
  for(let i=0;i<10;i++){
    // code
  }else{
    // code
  }
}

// 👍 Good
if (a === b) {
  for (let i = 0; i < 10; i++) {
    // code
  } else {
    // code
  }
}
```

<br/>

**`switch`와 `while`은 바로 다음에 “(“를 사용한다.**
```jsx
// 👎 Bad
switch (x) {
  // code
}

while (x < 10) {
  // code
}

// 👍 Good
switch(x) {
  // code
}

while(x < 10) {
  // code
}
```

<br/>

**`bool` 값을 반환하는 함수 이름은 `is` 혹은 `has`로 시작합니다.**
```jsx
// 👎 Bad
function checkValid() {
  return true;
}

// 👍 Good
function isValid() {
  return true;
}

function hasItems() {
  return true;
}
```

<br/>

**파일 이름명은 언더바(_)로 시작하지 않는다.**
```jsx
// 👎 Bad
_example.js

// 👍 Good
example.js
```
</details>

<br/>

## Git
<details>
  <summary>Commit Message</summary>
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

</details>

<details>
  <summary>Branch</summary>
<br/>

1. **메인 브랜치 (Main Branch)**
- **`main`** 또는 **`master`**: 배포 가능한 최종 버전을 유지하는 브랜치입니다. 
- 이 브랜치는 항상 안정적인 상태를 유지해야 하며, 코드 리뷰와 테스트를 통과한 코드만 병합됩니다.
- 건드리시면 안됩니다.

<br/>

2. **개발 브랜치 (Development Branch)**
- **`develop`**: 새로운 기능 개발, 버그 수정 등이 진행되는 브랜치입니다. 
- 개발 작업은 `develop` 브랜치에서 이루어지며, 충분한 테스트가 완료되면 `main` 브랜치로 병합됩니다.
- 스크럼 마스터가 관리합니다.

<br/>

3. **기능 브랜치 (Feature Branch)**
- **`feature/기능/개발자이름`**: 새로운 기능을 개발할 때 사용합니다. 
- `develop` 브랜치에서 파생되며, 기능 개발이 완료되면 `develop` 브랜치로 병합합니다.
    - 예시: `feature/user-login/john`, `feature/add-payment-gateway/anna`

<br/>

4. **버그 수정 브랜치 (Bugfix Branch)**
- **`bugfix/버그명/개발자이름`**: 버그를 수정할 때 사용합니다. 
- 주로 `develop` 브랜치에서 파생되며, 수정이 완료되면 `develop` 브랜치로 병합합니다.
    - 예시: `bugfix/fix-login-error/john`, `bugfix/correct-date-format/anna`

<br/>

5. **핫픽스 브랜치 (Hotfix Branch)**
- **`hotfix/수정사항/개발자이름`**: 배포된 버전에서 발생한 긴급한 버그를 수정할 때 사용합니다. 
- `main` 브랜치에서 파생되며, 수정이 완료되면 `main` 및 `develop` 브랜치에 병합됩니다.
    - 예시: `hotfix/fix-security-vulnerability/john`, `hotfix/urgent-bugfix/anna`

<br/>

6. **릴리즈 브랜치 (Release Branch)**
- **`release/버전명`**: 배포를 준비할 때 사용합니다. 
- `develop` 브랜치에서 파생되며, 버그 수정 및 최종 조정을 거친 후 `main` 브랜치에 병합됩니다. 
- 또한, 이 브랜치는 `develop` 브랜치에도 병합됩니다.
    - 예시: `release/1.0.0`, `release/2.1.3`

<br/>

예시) **feature/기능/ 해당 개발자 이름**

사자가 로그인페이지를 만드는 브랜치 : feature/login/Lion

</details>

<br/><br/>

## HTML
<details>
  <summary>HTML</summary>
<br/>

**소문자 태그 이름 및 속성명 사용**
- HTML은 DTD의 명세에 맞게 작성하며, W3C Validation을 통과해야 합니다.
- DTD를 제외한 모든 엘리먼트와 애트리뷰트는 소문자로 작성합니다.

```html
<!-- 👎 Bad -->
<SPAN Class="desc">간단한 설명</SPAN>
<!-- 👍 Good -->
<span class="desc">간단한 설명</span>
```

<br/>

**속성 값에 큰따옴표(" ") 사용**
```html
<!-- 👎 Bad -->
<input type=text name=username>
<!-- 👍 Good -->
<input type="text" name="username">
```

<br/>

**자체 닫힘 태그(Self-closing tags) 사용**
```html
<!-- 👎 Bad -->
<img src="image.jpg" alt="Image">
<!-- 👍 Good -->
<img src="image.jpg" alt="Image" />
```

<br/>

**의미론적 태그(Semantic tags) 사용**
```html
<!-- 👎 Bad -->
<div id="header">Header Content</div>
<!-- 👍 Good -->
<header>Header Content</header>
```

<br/>

**모든 이미지 태그에  alt 속성 추가**
```html
<!-- 👎 Bad -->
<img src="image.jpg">
<!-- 👍 Good -->
<img src="image.jpg" alt="Descriptive text" />
```

<br/>

**필요할 경우 주석 추가**
```html
<!-- 👎 Bad -->
<div class="container">
  <!-- container start -->
  <p>Content</p>
  <!-- container end -->
</div>
<!-- 👍 Good -->
<div class="container">
  <!-- This is the main content container -->
  <p>Content</p>
</div>
```

<br/>

**type이 image인 경우 `alt` 애트리뷰트를 반드시 선언**
```html
<!-- 👎 Bad -->
<input type="image" src="submit.png">
<!-- 👍 Good -->
<input type="image" src="submit.png" alt="Submit button">
```

<br/>

**폼 요소는 `for` 애트리뷰트를 부여**
- `<input>`, `<select>`, `<textarea>`와 같은 폼 요소는 `for` 애트리뷰트를 부여하여 해당 요소의 `id` 값과 동일한 이름으로 연결(coupling)합니다.
- 단 레이블 명이 위치할 공간이 없는 경우 `title` 애트리뷰트로 대체할 수 있습니다.
- `<label>` 안에 `<input>` 엘리먼트가 있는 경우에는 `for`와 `id`를 이용하여 연결하지 않아도 됩니다.

```html
<!-- for, id를 이용한 커플링 -->
<input type="radio" name="alignment" id="align_left"><label for="align_left">왼쪽 정렬</label>
<!-- <label>안에 <input> 엘리먼트가 있는 경우 -->
<label><input type="checkbox" name="sports">축구</label>
```

</details>

<br/><br/>

## CSS
<details>
  <summary>CSS</summary>
<br/>

**의미있고 읽기 쉬운 클래스 및 아이디 이름 사용**
```scss
// 👎 Bad
.cls-1 { color: red; }
// 👍 Good
.error-message { color: red; }
```

<br/>

**클래스와 아이디 이름에 소문자와 하이픈(-) 사용**

```scss
// 👎 Bad
.ErrorMessage { color: red; }
// 👍 Good
.error-message { color: red; }
```

<br/>

**모든 속성 정의 끝에 세미콜론(;) 사용**

```scss
// 👎 Bad
.example {
  color: red
  background: yellow
}
// 👍 Good
.example {
  color: red;
  background: yellow;
}
```

<br/>

**논리적인 순서로 속성 정렬**

```scss
// 👎 Bad
.example {
  border: 1px solid black;
  color: red;
  background: yellow;
}
// 👍 Good
.example {
  color: red;
  background: yellow;
  border: 1px solid black;
}
```

<br/>

**0 값에는 단위를 생략**

```scss
// 👎 Bad
.example {
  margin: 0px;
}
// 👍 Good
.example {
  margin: 0;
}
```

<br/>

**필요할 경우 주석 추가**

```scss
// 👎 Bad
.example {
  color: red;
  background: yellow; // setting background
}
// 👍 Good
// error message styles
.example {
  color: red;
  background: yellow;
}
```

</details>

<br/><br/><br/>
