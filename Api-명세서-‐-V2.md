# Login Api

## Api 상세
|HTTP Method|API Endpoint|Description|
|-|-|-|

# Tag Api

## 요약
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`GET`|`/api/v2/tags|태그 목록 조회|
|`POST`|`/api/v2/tags`|태그 생성|
|`PUT`|`/api/v2/tags`|태그 수정|
|`DELETE`|`/api/v2/tags`|태그 삭제|

## Api 상세

### 태그 목록 조회

|HTTP Method|API Endpoint|Description|
|-|-|-|
|`GET`|`/api/v2/tags|사용자가 등록한 전체 태그 목록을 조회합니다.|

|요청예시|응답예시|
|-|-|
|-|[<br>&emsp;{<br>&emsp;&emsp;"tagId" : 1,<br>&emsp;&emsp;"tagName" : "태그이름예시1",<br>&emsp;&emsp;"tagOrder" : 2,<br>&emsp;&emsp;"colorNumber" : 25,<br>&emsp;&emsp;"userId" : 1<br>&emsp;},<br>&emsp;{<br>&emsp;&emsp;"tagId" : 2,<br>&emsp;&emsp;"tagName" : "태그이름예시2",<br>&emsp;&emsp;"tagOrder" : 4,<br>&emsp;&emsp;"colorNumber" : 12,<br>&emsp;&emsp;"userId" : 1<br>&emsp;}<br>]|

---

### 태그 생성

|HTTP Method|API Endpoint|Description|
|-|-|-|
|`POST`|`/api/v2/tags`|태그이름과 색을 받아 태그를 생성합니다.|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"tagName" : "태그이름1",<br>&emsp;"colorNumber" : 9<br>}| |

---

### 태그 수정

|HTTP Method|API Endpoint|Description|
|-|-|-|
|`PUT`|`/api/v2/tags`|태그 수정|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"tagId": 2,<br>&emsp;"tagName" : "수정된태그이름222",<br>&emsp;"colorNumber" : 9<br>}| |




# Folder Api

## 요약
|HTTP Method|API Endpoint|Description|
|-|-|-|

## Api 상세

# Pick Api

## 요약
|HTTP Method|API Endpoint|Description|
|-|-|-|


## Api 상세
