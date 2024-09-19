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

## 트러블 슈팅 목록 📚
1. [Error 01: 포켓 베이스 메일링 기능 불가](#error-01-포켓-베이스-메일링-기능-불가)
2. [Error 02: 파일명 대소문자 구분에 의한 Netilfy 배포 실패](#error-02-파일명-대소문자-구분에-의한-netilfy-배포-실패)
3. [Error 03: HEAD.lock 파일 존재로 인한 Git 명령어 실행 불가](#error-03-headlock-파일-존재로-인한-git-명령어-실행-불가)


<br/><br/>

---

<br/>

##  💥 Error 01: 포켓 베이스 메일링 기능 불가
<img src="https://github.com/user-attachments/assets/cdf64012-66bc-498a-930f-19ce46dbffac" alt="포켓 베이스 메일링 기능 불가 이미지" width="770" height="580" />

<br/><br/>

**발생 시점 및 증상**
- 비밀번호 변경 시 비밀번호 재설정 이메일을 전송하는 로직을 구현하는 중 발생하였다.
- 성공적으로 데이터 존재 여부를 확인하고 출력까지 하지만 실제로 이메일이 이메일 주소로 전송되지 않았다.

<br/><br/>

**구현 로직**
- 사용자가 입력한 이메일이 데이터 베이스에 존재할 경우, 해당 이메일로 비밀번호 설정을 요청하는 이메일 전송한다.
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

<br/><br/>

**원인**
- 포켓 베이스 측의 메일링 오류인 것으로 보인다.
  - [Pocketbase 비밀번호 찾기 이메일 오류](https://github.com/pocketbase/pocketbase/discussions/4809)

<br/><br/>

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

<br/><br/>

**참고**
- [비밀번호 찾기 메일링 오류](https://www.notion.so/Error-1-5c0098dea75b44af840b857cd46e8bcc?pvs=4#bfe9a4e320064ed4bc6a461d7330f9d5)

- [mailsend](https://www.mailersend.com/)

<br/><br/>

---

<br/><br/>

##  💥 Error 02: 파일명 대소문자 구분에 의한 Netilfy 배포 실패
<img src="https://github.com/user-attachments/assets/0fe42a9f-a8ed-4394-b496-13c132c8bfb1" alt="파일명 대소문자 구분에 의한 Netilfy 배포 실패 이미지" width="850" height="450" />

<br/><br/>

**발생 시점**
- Netilfy 배포 시 SCSS 파일 경로를 찾을 수 없다는 경고 메시지와 함께 배포를 실패하였다.

<br/><br/>

**증상**
- `Lookbookpage.module.scss` 파일의 이름을 `LookbookPage.module.scss` 로 변경 후 Pull Request 하려 했으나 git에서 해당 변경 사항을 인식하지 못했다.
- vs code에서 빌드했을 때엔 오류 없이 배포 성공이라고 뜬다.
<img src="https://github.com/user-attachments/assets/934ccaab-92ac-4099-a548-a9e9266c73ce" alt="Netilfy 배포 실패 이미지" width="400" height="500" />

<br/><br/>

**원인**
- **VS Code 자체는 파일 시스템의 동작을 따른다.**
  - **Windows나 macOS**는 **대소문자를 구분하지 않는다.** <br/>
      그렇기 때문에 VS Code에서 파일 이름을 바꿔도 변경이 감지되지 않거나 제대로 적용되지 않는 문제가 발생할 수 있다.
  - **Linux**는 **대소문자를 구분한다.**
       - **Netlify**는 리눅스 기반의 빌드 환경을 사용하므로 파일 이름의 대소문자를 구분한다.
  - **Git은 대소문자를 구분한다.** <br/>
      그렇기 때문에 파일 이름에 대소문자 차이가 생겼을 때,  Git은 이를 새로운 파일명으로 인식해야 하지만 운영체제의 파일 시스템이 이를 무시할 경우 Git이 제대로 인식 & 처리하지 못한다. <br/>
  ➡︎ 그래서 **Windows나 macOS** 환경에서는 Git이 파일명을 변경한 것을 감지하지 못하거나, 파일 변경이 제대로 적용되지 않는 문제가 생긴다.

<br/><br/>

**해결 방법**
1. **Git 캐시를 초기화**하여 대소문자 변경을 강제로 인식시키는 방법

```bash
git rm --cached <filename>
git add <filename>
git commit -m "Fix filename case issue"
```

<br/>

2. **Git 설정을 대소문자 구분을 강제하도록 설정**
- 대소문자 변경을 인식하게 한다.

```bash
git config core.ignorecase false
```

<br/>
  
3. **파일명 강제 변경**
- Git의 캐시를 강제로 초기화하여 대소문자 변경을 감지하도록 한다.
  - `git mv` 명령을 사용하여 파일 이름을 임시로 변경한 후, 다시 원래 이름으로 변경하면 Git이 대소문자 변경을 인식할 수 있다.

<br/><br/>

**참고**
- [Git에서 대소문자 구분 문제 해결 (StackOverflow)](https://stackoverflow.com/questions/17683458/how-do-i-commit-case-sensitive-only-filename-changes-in-git)
- [Git과 macOS 대소문자 문제 해결 (GitHub)](https://github.com/git/git/issues/712)
- [파일/폴더명의 대소문자를 구분하지 않는 문제](https://doqtqu.tistory.com/357)

<br/><br/>

---

<br/><br/>

##  💥 Error 03: HEAD.lock 파일 존재로 인한 Git 명령어 실행 불가
<img src="https://github.com/user-attachments/assets/b5621331-f93d-4935-b1cc-94b80137fe12" alt="HEAD.lock 파일 존재로 인한 Git 명령어 실행 불가 이미지" width="850" height="450" />

<br/><br/>

**발생 시점 및 증상**
- git에서 브랜치를 변경하려고 `git switch` 명령어를 실행했을 때 발생하였다.
- `"Another git process seems to be running"`이라는 메시지와 함께 `HEAD.lock` 파일이 이미 존재하여 명령어 실행이 불가능한 상태였다.

<br/><br/>

**원인**
- Git은 여러 Git 명령어가 동시에 실행되지 않도록 보호하기 위해 잠금 파일(`HEAD.lock`)을 생성한다. 
이 잠금 파일은 커밋, 브랜치 전환 등 중요한 작업이 진행 중일 때 생성되며, 해당 작업이 완료되면 Git이 자동으로 삭제한다.
- 그러나 비정상적인 종료(ex. Git 프로세스가 강제로 종료되거나 시스템 오류)가 발생하면, 잠금 파일이 삭제되지 않고 남아 있을 수 있다. 
이로 인해 이후 Git 명령어를 실행할 때, "잠금 파일이 이미 존재"한다는 에러가 발생하게 된다.

<br/><br/>

**해결 방법**
- Git의 잠금 파일을 수동으로 삭제
```bash
cd ~/Topten-react-project/Topten/.git

rm HEAD.lock
```

<br/><br/>

**참고**
- [cannot lock ref 'HEAD': Unable to create 'G:/folder/.git/HEAD.lock': File exists](https://stackoverflow.com/questions/64413854/fatal-cannot-lock-ref-head-unable-to-create-g-folder-git-head-lock-file)

- [git 문서](https://git-scm.com/docs/git#Documentation/git.html)

<br/><br/><br/>
