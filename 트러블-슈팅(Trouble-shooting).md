# 트러블 슈팅(Trouble shooting)
- 바닐라 자바스크립트를 사용하여 티빙(TVING) 플랫폼을 클론 코딩하는 과정에서 발생한 문제과 해결 방법을 작성하였습니다. 

1. **지식 공유**: 팀 내에서 축적된 문제 해결 경험과 지식을 공유하여, 유사한 문제를 겪었을 때 유용하게 활용할 수 있도록 한다.
2. **생산성 향상**: 문제 해결에 소요되는 시간을 줄인다.
3. **문서화**: 프로젝트와 관련된 모든 트러블 슈팅 정보를 한 곳에 모아 체계적으로 문서화함으로써, 검색과 참조를 용이하게 한다.

<br/><br/>

## 트러블 슈팅 목록 📚
1. [Error 1: 포켓 베이스 메일링 기능 불가](#error-01)
2. [Error 2: 파일명 대소문자 구분에 의한 Netilfy 배포 실패](#error-02)
3. [Error 3: HEAD.lock 파일 존재로 인한 Git 명령어 실행 불가](#error-03)

<br/><br/>

---

<br/>

##  💥 Error 01
### 포켓 베이스 메일링 기능 불가
<img src="https://github.com/user-attachments/assets/cdf64012-66bc-498a-930f-19ce46dbffac" alt="포켓 베이스 메일링 기능 불가 이미지" width="770" height="580" />

<br/>

**발생 시점**
- 비밀번호 변경 시 비밀번호 재설정 이메일을 전송하는 로직을 구현하는 중 발생하였다.

<br/>

**구현 로직**
- 사용자가 입력한 이메일이 데이터 베이스에 존재할 경우, 해당 이메일로 비밀번호 설정을 요청하는 이메일 전송한다.

<br/>

**증상**
- 성공적으로 데이터 존재 여부를 확인하고 출력까지 하지만 실제로 이메일이 이메일 주소로 전송되지 않았다.

```
// 데이터 검증 및 서버 요청
  try {
    const user = await pb
      .collection('users')
      .getFirstListItem(`userID="${name}" && email="${email}"`);
    console.log('사용자:', user);

    // 사용자 이메일로 비밀번호 재설정 이메일 요청
    await pb.collection('users').requestPasswordReset(email);
    console.log('비밀번호 재설정 이메일이 전송되었습니다.');

    // 이메일 발송 성공 메시지 출력
    alert(
      email +
        '로 비밀번호 초기화 이메일을 발송했습니다. 비밀번호 재설정 후 로그인하세요.'
    );

  } catch (error) {
    console.error('사용자가 존재하지 않습니다.', error);
    setWarnings({ ...warnings, email: '사용자를 찾을 수 없습니다.' });
  }
```

<br/>

**원인**
- 포켓 베이스 측의 메일링 오류인 것으로 보인다.
  - [Pocketbase 비밀번호 찾기 이메일 오류](https://github.com/pocketbase/pocketbase/discussions/4809)

<br/>

**해결 방법**
1. 포켓 베이스 설정에서 SMTP 메일 서버 활성화
2. SMTP 서비스를 제공하는 무료 서버 호스팅 [Mailersend](https://www.mailersend.com/) 사이트 활용
3. Add domain으로 새로운 임시 도메인 생성
4. mailserver에서 도메인 설정
5. 포켓 베이스의 STMP 설정에서 mailserver의 도메인 정보를 설정
    - Username부분에 입력한 메일주소는 
    Sender address 있는 부분이랑 일치해야 에러가 나지 않는다.
    - Sender address: 송신 주소
        - 변경 불가능(고정해야 한다.)
    - Sender name: 이메일 수신할 때 뜨는 송신자 이름
        - 변경 가능

<br/>

**참고**
- [비밀번호 찾기 메일링 오류](https://www.notion.so/Error-1-5c0098dea75b44af840b857cd46e8bcc?pvs=4#bfe9a4e320064ed4bc6a461d7330f9d5)

- [mailsend](https://www.mailersend.com/)

<br/><br/>

---

<br/><br/>

##  💥 Error 02
### 파일명 대소문자 구분에 의한 Netilfy 배포 실패
<img src="https://github.com/user-attachments/assets/0fe42a9f-a8ed-4394-b496-13c132c8bfb1" alt="파일명 대소문자 구분에 의한 Netilfy 배포 실패 이미지" width="850" height="450" />

<br/>

**발생 시점**
- Netilfy 배포 시 SCSS 파일 경로를 찾을 수 없다는 경고 메시지와 함께 배포를 실패하였다.

<br/>

**증상**
- `Lookbookpage.module.scss` 파일의 이름을 `LookbookPage.module.scss` 로 변경 후 Pull Request 하려 했으나 git에서 해당 변경 사항을 인식하지 못했다.
- vs code에서 빌드했을 때엔 오류 없이 배포 성공이라고 뜬다.
<img src="https://github.com/user-attachments/assets/934ccaab-92ac-4099-a548-a9e9266c73ce" alt="Netilfy 배포 실패 이미지" width="850" height="450" />

<br/>

**원인**
- 포켓 베이스 측의 메일링 오류인 것으로 보인다.
[Pocketbase 비밀번호 찾기 이메일 오류](https://github.com/pocketbase/pocketbase/discussions/4809)

<br/>

**해결 방법**
1. 포켓 베이스 설정에서 SMTP 메일 서버 활성화

<br/>

**참고**
- [비밀번호 찾기 메일링 오류](https://www.notion.so/Error-1-5c0098dea75b44af840b857cd46e8bcc?pvs=4#bfe9a4e320064ed4bc6a461d7330f9d5)

- [mailsend](https://www.mailersend.com/)

<br/><br/>

---

<br/><br/>

## 💥 Error 03
### 템플릿 내부의 노드를 찾지 못하는 문제
- **발생 시점 및 증상**
  - 카드 컴포넌트를 동적으로 insert 하는 와중에 템플릿 내부의 노드를 찾지 못하는 문제가 발생
<br/>

- **원인**
  - 슬라이드가 생성되기 이전에 DOM에 접근하였기 때문에 발생한 문제
<br/>

- **해결 방법**
  - 슬라이드가 형성된 이후 해당 코드를 실행하기 위해 해당 코드를 함수로 만들고, 슬라이드 형성 후 코드에 함수 실행을 추가하여 해결

<br/><br/><br/>
