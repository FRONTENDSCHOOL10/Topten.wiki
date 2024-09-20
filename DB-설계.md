# DB 설계

### 목차
1. [회원정보](#1-회원정보)
2. [의상 카드](#2-의상-카드)
3. [룩북](#3-룩북)
4. [좋아요 관리](#4-좋아요-관리)
5. [의상카드 리스트](#5-의상카드-리스트)
6. [북마크 관리 리스트](#6-북마크-관리-리스트)

<br/><br/>

---

## 1. 회원정보
![image](https://github.com/user-attachments/assets/a3429c40-877d-4609-b26e-555b87342792)

**필수**
1. **아이디**: `userID` (Plain text)
2. **이메일**: `userEmail` (Email)
3. **비밀번호**: `userPassword` (Plain text)
4. **비밀번호 확인**: `userPasswordCheck` (Plain text)

<br/>

**닉네임**
- **닉네임**: `userNickName` (Plain text)

<br/>

### 성별
- **성별**: `userGender` (Select)
  - 선택 옵션: 남자, 여자, 선택없음

<br/>

### 체형
- **상의 사이즈**: `userSize` (Select)
  - 선택 옵션: XS, S, M, L, XL, 2XL, 3XL, 4XL
- **하의 사이즈**: (Select)이다.
  - 선택 옵션: XS, S, M, L, XL, 2XL, 3XL, 4XL

<br/>

### 퍼스널 컬러
- **퍼스널 컬러**: `userColor` (Select)
  - 선택 옵션: 봄 웜, 봄 쿨, 여름 웜, 여름 쿨, 가을 웜, 가을 쿨, 겨울 웜, 겨울 쿨

<br/>

### 프로필 사진
- **프로필 사진**: `userPhoto` (File)

<br/><br/>

## 2. 의상 카드
![image](https://github.com/user-attachments/assets/57309ad9-8d81-45d8-bfe6-e6844049d4b1)

### 제품명
- **제품명**: `costumeTitle` (Plain text)

<br/>

### 브랜드명
- **브랜드명**: `costumeBrand` (Plain text)

<br/>

### 구매처
- **구매처**: `costumeLink` (JSON 객체)
   - 구매처(키)와 링크(값)으로 관리된다.

<br/>

### 썸네일 이미지
- **썸네일 이미지**: `costumeImage` (File)

<br/>

### 계절
- **계절**: `costumeSeason` (Select)
  - 선택 옵션: 봄, 여름, 가을, 겨울

<br/>

### 날씨
- **날씨**: `isRainsnow` (Bool)이다.
  - 비/눈 등 특수 날씨에 노출될 때 필요하다.

<br/>

### 기온
- **기온**: `costumeTemperature` (Select)이다.
  - 선택 옵션: 4° ↓, 5°~8°, 9°~11°, 12°~16°, 17°~19°, 20°~22°, 23°~27°, 28° ↑이다.

<br/>

### 카테고리
- **카테고리**: `costumeCategory` (Select or Relation or JSON)이다.
  - 선택 옵션: 
    1. 상의: 반팔, 긴팔
    2. 하의: 반바지, 긴바지
    3. 아우터: 가디건, 패딩・코트
    4. 원피스/스커트
    5. 액세서리

<br/><br/>

## 3. 룩북
![image](https://github.com/user-attachments/assets/1bb1af76-507c-4655-9103-126a648b69b7)

### 의상카드 관리
- 룩북에서 의상카드를 관리한다.

<br/>

### 계절 필터
- 계절 필터를 적용하여 의상카드를 필터링한다.

<br/><br/>

## 4. 좋아요 관리
![image](https://github.com/user-attachments/assets/353b327e-1eaa-4736-8849-d00ec3c70175)

### 좋아요 필터링
- 좋아요한 의상카드들만 수집한다.

<br/>

### 필터링 기준
- 기온과 의상카테고리를 기준으로 필터링한다.

<br/><br/>

## 5. 의상카드 리스트
### 의상카드를 관리하는 리스트이다.

<br/><br/>

## 6. 북마크 관리 리스트
![image](https://github.com/user-attachments/assets/2e6cce83-66c2-48ac-9b40-cedf378af2f2)

### 북마크 컴포넌트
1. **날짜**: `bookmarkDate` (DateTime)
2. **위치**: `bookmarkLocation` (Plain text)
3. **OOTD 의상카드**: 의상카드와 연동된다.
4. **코멘트**: `bookmarkComment` (Rich editor)
5. **별점**: `bookmarkRating` (Number)

<br/><br/>

