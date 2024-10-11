# Login Api

## Api 상세
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`GET`|`/api/auth/login/kakao`|카카오 로그인|
|`GET`|`/api/auth/login/naver`|네이버 로그인|
|`GET`|`/api/auth/login/google`|구글 로그인|

# Tag Api

## 요약
|HTTP Method|API Endpoint|Description|
|-|-|-|

[v2로 이관]



# Folder Api

## 요약
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`GET`|`/api/folders/`|기본 폴더 정보 조회|
|`GET`|`/api/folders/parent/{folderId}`|특정 폴더에 속한 폴더 정보 조회|
|`POST`|`/api/folders/`|폴더 생성|
|`PUT`|`/api/folders/{folderId}`|폴더 이름 변경|

## Api 상세

### 기본 폴더 정보 조회
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`GET`|`/api/folders/`|기본 폴더 정보 조회|

|요청예시|응답예시|
|-|-|
| |{<br>&emsp;"userId" : `현재 사용자 id`,<br>&emsp;"RECYCLE_BIN" : `휴지통 폴더 id`,<br>&emsp;"UNCLASSIFIED" : `미분류 폴더 id`,<br>&emsp;"ROOT" : `최상위 폴더 id`<br>}|

세부사항
- 사용자의 기본 폴더 id를 제공
- 모든 id는 숫자값임

---

### 특정 폴더에 속한 폴더 정보 조회
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`GET`|`/api/folders/parent/{folderId}`|특정 폴더에 속한 폴더 정보 조회|

|요청예시|응답예시|
|-|-|
| |[<br>&emsp;{<br>&emsp;&emsp;"id" : 2,<br>&emsp;&emsp;"name" : "폴더이름2",<br>&emsp;&emsp;"parentFolderId" : 3,<br>&emsp;&emsp;"userId" : 1<br>&emsp;},<br>&emsp;{<br>&emsp;&emsp;"id" : 5,<br>&emsp;&emsp;"name" : "폴더이름5",<br>&emsp;&emsp;"parentFolderId" : 3,<br>&emsp;&emsp;"userId" : 1<br>&emsp;}<br>]|

---
### 폴더 생성
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`POST`|`/api/folders/`|폴더 생성|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"name" : "폴더이름"<br>}|{<br>&emsp;"id" : 1,<br>&emsp;"name" : "폴더이름",<br>&emsp;"parentFolderId" : null,<br>&emsp;"userId" : 1<br>}|

세부사항
- 현재 생성된 폴더는 임시폴더이므로 `PUT` `/api/structures/folders`를 호출하여 적절한 폴더 밑으로 이동시킨후 사용 가능
- 폴더이름이 중복되면 예외발생
  - 중복은 해당 사용자가 등록한 폴더명에서만 체크

---

### 폴더 이름 변경
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`PUT`|`/api/folders/{folderId}`|폴더 이름 변경|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"name" : "폴더이름"<br>}| |

세부사항
- 중복된 이름으로 변경시 예외 발생
  - 중복은 해당 사용자가 등록한 폴더명에서만 체크

# Pick Api

## 요약
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`GET`|/api/picks/{pickId}|픽 상세 정보 조회|
|`GET`|/api/picks|본인 폴더 픽 리스트 조회|
|`GET`|/api/picks?parentId=1|부모 폴더 픽 리스트 조회|
|`GET`|/api/picks?folderType=UNCLASSIFIED|미분류 폴더 픽 리스트 조회|
|`POST`|/api/picks|픽 생성(미분류 폴더로 생성), 이동하고 싶으면 이동 요청하기|
|`PUT`|/api/picks|픽(제목, 메모, 태그) 수정|
|`DELETE`|/api/picks|픽 삭제|

## Api 상세

### 픽 상세 정보 조회
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`GET`|/api/picks/{pickId}|픽 상세 정보 조회|

|요청예시|응답예시|
|-|-|
| |{<br>&emsp;"id": 2,<br>&emsp;"title": "제목",<br>&emsp;"memo": "메모",<br>&emsp;"folderId": 1,<br>&emsp;"userId": 1,<br>&emsp;"tagList": [<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"tagId": 1,<br>&emsp;&emsp;&emsp;"tagName": "tag1",<br>&emsp;&emsp;&emsp;"tagOrder": 0,<br>&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;},<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"tagId": 2,<br>&emsp;&emsp;&emsp;"tagName": "tag2",<br>&emsp;&emsp;&emsp;"tagOrder": 1,<br>&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;},<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"tagId": 3,<br>&emsp;&emsp;&emsp;"tagName": "tag3",<br>&emsp;&emsp;&emsp;"tagOrder": 2,<br>&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;},<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"tagId": 4,<br>&emsp;&emsp;&emsp;"tagName": "tag4",<br>&emsp;&emsp;&emsp;"tagOrder": 3,<br>&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;},<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"tagId": 5,<br>&emsp;&emsp;&emsp;"tagName": "tag5",<br>&emsp;&emsp;&emsp;"tagOrder": 4,<br>&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;}<br>&emsp;],<br>&emsp;"linkUrlResponse": {<br>&emsp;&emsp;"id": 2,<br>&emsp;&emsp;"url": "title",<br>&emsp;&emsp;"imageUrl": null<br>&emsp;}<br>}|
- - -
### 본인 폴더 픽 리스트 조회
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`GET`|/api/picks|본인 폴더 픽 리스트 조회|

|요청예시|응답예시|
|-|-|
| |[<br>&emsp;{<br>&emsp;&emsp;"id": 2,<br>&emsp;&emsp;"title": "제목",<br>&emsp;&emsp;"memo": "메모",<br>&emsp;&emsp;"folderId": 1,<br>&emsp;&emsp;"userId": 1,<br>&emsp;&emsp;"tagList": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 1,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag1",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 0,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 2,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag2",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 1,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 3,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag3",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 2,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 4,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag4",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 3,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 5,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag5",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 4,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"linkUrlResponse": {<br>&emsp;&emsp;&emsp;"id": 2,<br>&emsp;&emsp;&emsp;"url": "title",<br>&emsp;&emsp;&emsp;"imageUrl": null<br>&emsp;&emsp;}<br>&emsp;},<br>&emsp;{<br>&emsp;&emsp;"id": 3,<br>&emsp;&emsp;"title": "string",<br>&emsp;&emsp;"memo": "string",<br>&emsp;&emsp;"folderId": 1,<br>&emsp;&emsp;"userId": 1,<br>&emsp;&emsp;"tagList": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 3,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag3",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 2,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 4,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag4",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 3,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 1,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag1",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 0,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"linkUrlResponse": {<br>&emsp;&emsp;&emsp;"id": 1,<br>&emsp;&emsp;&emsp;"url": "string",<br>&emsp;&emsp;&emsp;"imageUrl": "string"<br>&emsp;&emsp;}<br>&emsp;}<br>]
|
- - -
### 부모 폴더 픽 리스트 조회
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`GET`|/api/picks?parentId=1|부모 폴더 픽 리스트 조회|

|요청예시|응답예시|
|-|-|
| |[<br>&emsp;{<br>&emsp;&emsp;"id": 2,<br>&emsp;&emsp;"title": "제목",<br>&emsp;&emsp;"memo": "메모",<br>&emsp;&emsp;"folderId": 1,<br>&emsp;&emsp;"userId": 1,<br>&emsp;&emsp;"tagList": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 1,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag1",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 0,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 2,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag2",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 1,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 3,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag3",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 2,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 4,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag4",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 3,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 5,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag5",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 4,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"linkUrlResponse": {<br>&emsp;&emsp;&emsp;"id": 2,<br>&emsp;&emsp;&emsp;"url": "title",<br>&emsp;&emsp;&emsp;"imageUrl": null<br>&emsp;&emsp;}<br>&emsp;},<br>&emsp;{<br>&emsp;&emsp;"id": 3,<br>&emsp;&emsp;"title": "string",<br>&emsp;&emsp;"memo": "string",<br>&emsp;&emsp;"folderId": 1,<br>&emsp;&emsp;"userId": 1,<br>&emsp;&emsp;"tagList": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 3,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag3",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 2,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 4,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag4",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 3,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 1,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag1",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 0,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"linkUrlResponse": {<br>&emsp;&emsp;&emsp;"id": 1,<br>&emsp;&emsp;&emsp;"url": "string",<br>&emsp;&emsp;&emsp;"imageUrl": "string"<br>&emsp;&emsp;}<br>&emsp;}<br>]|
- - -
### 미분류 폴더 픽 리스트 조회
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`GET`|/api/picks?folderType=UNCLASSIFIED|미분류 폴더 픽 리스트 조회|

|요청예시|응답예시|
|-|-|
| |[<br>&emsp;{<br>&emsp;&emsp;"id": 2,<br>&emsp;&emsp;"title": "제목",<br>&emsp;&emsp;"memo": "메모",<br>&emsp;&emsp;"folderId": 1,<br>&emsp;&emsp;"userId": 1,<br>&emsp;&emsp;"tagList": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 1,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag1",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 0,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 2,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag2",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 1,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 3,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag3",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 2,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 4,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag4",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 3,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 5,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag5",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 4,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"linkUrlResponse": {<br>&emsp;&emsp;&emsp;"id": 2,<br>&emsp;&emsp;&emsp;"url": "title",<br>&emsp;&emsp;&emsp;"imageUrl": null<br>&emsp;&emsp;}<br>&emsp;},<br>&emsp;{<br>&emsp;&emsp;"id": 3,<br>&emsp;&emsp;"title": "string",<br>&emsp;&emsp;"memo": "string",<br>&emsp;&emsp;"folderId": 1,<br>&emsp;&emsp;"userId": 1,<br>&emsp;&emsp;"tagList": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 3,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag3",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 2,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 4,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag4",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 3,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;},<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"tagId": 1,<br>&emsp;&emsp;&emsp;&emsp;"tagName": "tag1",<br>&emsp;&emsp;&emsp;&emsp;"tagOrder": 0,<br>&emsp;&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"linkUrlResponse": {<br>&emsp;&emsp;&emsp;"id": 1,<br>&emsp;&emsp;&emsp;"url": "string",<br>&emsp;&emsp;&emsp;"imageUrl": "string"<br>&emsp;&emsp;}<br>&emsp;}<br>]|
- - -
### 픽 생성
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`POST`|/api/picks|픽 생성(미분류 폴더로 생성), 이동하고 싶으면 이동 요청하기|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"memo": "메모",<br>&emsp;"title": "제목",<br>&emsp;"tagIdList": [<br>&emsp;&emsp;3, 1, 2<br>&emsp;],<br>&emsp;"linkRequest": {<br>&emsp;&emsp;"url": "/url",<br>&emsp;&emsp;"title": "링크 제목",<br>&emsp;&emsp;"description": "링크 설명",<br>&emsp;&emsp;"imageUrl": "/imageUrl"<br>&emsp;}<br>}|{<br>&emsp;"id": 4,<br>&emsp;"title": "제목",<br>&emsp;"memo": "메모",<br>&emsp;"folderId": 1,<br>&emsp;"userId": 1,<br>&emsp;"tagList": [<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"tagId": 3,<br>&emsp;&emsp;&emsp;"tagName": "tag3",<br>&emsp;&emsp;&emsp;"tagOrder": 2,<br>&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;},<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"tagId": 1,<br>&emsp;&emsp;&emsp;"tagName": "tag1",<br>&emsp;&emsp;&emsp;"tagOrder": 0,<br>&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;},<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"tagId": 2,<br>&emsp;&emsp;&emsp;"tagName": "tag2",<br>&emsp;&emsp;&emsp;"tagOrder": 1,<br>&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;}<br>&emsp;],<br>&emsp;"linkUrlResponse": {<br>&emsp;&emsp;"id": 3,<br>&emsp;&emsp;"url": "링크 제목",<br>&emsp;&emsp;"imageUrl": null<br>&emsp;}<br>}|

세부 사항
- 응답은 우선 모든 정보를 담아두었음.
- 클라이언트 측에서 생성되었을 때 데이터가 필요없다고 판단되는 경우 응답은 제거할 수 있음. 
- - -
### 픽 수정
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`PUT`|/api/picks|픽(제목, 메모, 태그) 수정|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"id": 2,<br>&emsp;"title": "제목제목",<br>&emsp;"memo": "메모메모",<br>&emsp;"tagIdList": [<br>&emsp;&emsp;1, 3, 4<br>&emsp;]<br>}|{<br>&emsp;"id": 2,<br>&emsp;"title": "제목제목",<br>&emsp;"memo": "메모메모",<br>&emsp;"folderId": 1,<br>&emsp;"userId": 1,<br>&emsp;"tagList": [<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"tagId": 1,<br>&emsp;&emsp;&emsp;"tagName": "tag1",<br>&emsp;&emsp;&emsp;"tagOrder": 0,<br>&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;},<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"tagId": 3,<br>&emsp;&emsp;&emsp;"tagName": "tag3",<br>&emsp;&emsp;&emsp;"tagOrder": 2,<br>&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;},<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"tagId": 4,<br>&emsp;&emsp;&emsp;"tagName": "tag4",<br>&emsp;&emsp;&emsp;"tagOrder": 3,<br>&emsp;&emsp;&emsp;"colorNumber": 0,<br>&emsp;&emsp;&emsp;"userId": 1<br>&emsp;&emsp;}<br>&emsp;],<br>&emsp;"linkUrlResponse": {<br>&emsp;&emsp;"id": 2,<br>&emsp;&emsp;"url": "title",<br>&emsp;&emsp;"imageUrl": null<br>&emsp;}<br>}|

세부 사항
- 응답은 우선 모든 정보를 담아두었음.
- 클라이언트 측에서 생성되었을 때 데이터가 필요없다고 판단되는 경우 응답은 제거할 수 있음. 
- - -
### 픽 삭제
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`DELETE`|/api/picks|픽 삭제|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"id": 2<br>}||

# StructureApi

## 요약
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`GET`|`/api/structures/`|사용자 폴더구조 조회|
|`PUT`|`/api/structures/folders/{folderId}`|폴더 이동|
|`PUT`|`/api/structures/picks/{pickId}`|픽 이동|
|`DELETE`|`/api/structures/folders/{folderId}`|폴더 삭제|
|`DELETE`|`/api/structures/picks/{pickId}`|픽 삭제|

## Api 상세

### 사용자 폴더구조 조회
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`GET`|`/api/structures/`|사용자 폴더구조 조회|

|요청예시|응답예시|
|-|-|
| |{<br>&emsp;"root": [<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"id": "1",<br>&emsp;&emsp;&emsp;"type": "folder"<br>&emsp;&emsp;&emsp;"folderId": 1,<br>&emsp;&emsp;&emsp;"name": "Favorites",<br>&emsp;&emsp;&emsp;"children": []<br>&emsp;&emsp;},<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"id": "2",<br>&emsp;&emsp;&emsp;"type": "folder",<br>&emsp;&emsp;&emsp;"folderId": 5,<br>&emsp;&emsp;&emsp;"name": "Frontend",<br>&emsp;&emsp;&emsp;"children": [<br>&emsp;&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;&emsp;"id": "3",<br>&emsp;&emsp;&emsp;&emsp;&emsp;"type": "pick",<br>&emsp;&emsp;&emsp;&emsp;&emsp;"pickId": 3,<br>&emsp;&emsp;&emsp;&emsp;&emsp;"name": "React Hooks"<br>&emsp;&emsp;&emsp;&emsp;}<br>&emsp;&emsp;&emsp;]<br>&emsp;&emsp;}<br>&emsp;],<br>&emsp;"recycleBin": []<br>}|

세부사항
- `id`는 클라이언트에서 사용하는 `id`값, 서버에서는 `folderId`, `pickId`만 사용
- type : folder|pick
- 사용자의 폴더 구조를 제공
- 최소 회원가입시 다음과 같은 기본 폴더구조를 반환
```
{
  "root": [],
  "recycleBin": []
}
```

---

### 폴더 이동
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`PUT`|`/api/structures/folders/{folderId}`|폴더 이동|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"parentFolderId": `이동 목적지 폴더 id`,<br>&emsp;"structure": {<br>&emsp;&emsp;"root": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"id": 2,<br>&emsp;&emsp;&emsp;&emsp;"type": "folder",<br>&emsp;&emsp;&emsp;&emsp;"folderId": 7,<br>&emsp;&emsp;&emsp;&emsp;"name": "폴더 이름",<br>&emsp;&emsp;&emsp;&emsp;"children": []<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"recycleBin": []<br>&emsp;}<br>}| |

세부사항
- `structure`의 경우 _폴더를 이동한 후의 폴더구조_ 를 json트리 형태로 보내줘야함

---

### 픽 이동
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`PUT`|`/api/structures/picks/{pickId}`|픽 이동|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"parentFolderId": `이동 목적지 폴더 id`,<br>&emsp;"structure": {<br>&emsp;&emsp;"root": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"id": 2,<br>&emsp;&emsp;&emsp;&emsp;"type": "pick",<br>&emsp;&emsp;&emsp;&emsp;"pickId": 7,<br>&emsp;&emsp;&emsp;&emsp;"name": "픽 이름"<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"recycleBin": []<br>&emsp;}<br>}| |

세부사항
- `structure`의 경우 _픽을 이동한 후의 폴더구조_ 를 json트리 형태로 보내줘야함

---

### 폴더 삭제
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`DELETE`|`/api/structures/folders/{folderId}`|폴더 삭제|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"structure": {<br>&emsp;&emsp;"root": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"id": 2,<br>&emsp;&emsp;&emsp;&emsp;"type": "folder",<br>&emsp;&emsp;&emsp;&emsp;"folderId": 7,<br>&emsp;&emsp;&emsp;&emsp;"name": "폴더 이름",<br>&emsp;&emsp;&emsp;&emsp;"children": []<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"recycleBin": []<br>&emsp;}<br>}| |

세부사항
- `structure`의 경우 _폴더를 삭제한 후의 폴더구조_ 를 json트리 형태로 보내줘야함

---

### 픽 삭제
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`DELETE`|`/api/structures/picks/{pickId}`|픽 삭제|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"structure": {<br>&emsp;&emsp;"root": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"id": 2,<br>&emsp;&emsp;&emsp;&emsp;"type": "pick",<br>&emsp;&emsp;&emsp;&emsp;"pickId": 7,<br>&emsp;&emsp;&emsp;&emsp;"name": "픽 이름"<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"recycleBin": []<br>&emsp;}<br>}| |

세부사항
- `structure`의 경우 _픽을 삭제한 후의 폴더구조_ 를 json트리 형태로 보내줘야함
