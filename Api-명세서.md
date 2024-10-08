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
|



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

## Api 상세
[상원님 작성예정]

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
|{<br>&emsp;"rootId": `최상위 폴더 id`,<br>&emsp;"recycleBinId": `휴지통 id`,<br>&emsp;"parentFolderId": `이동하려는폴더 id`,<br>&emsp;"structure": {<br>&emsp;&emsp;"root": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"id": 2,<br>&emsp;&emsp;&emsp;&emsp;"type": "folder",<br>&emsp;&emsp;&emsp;&emsp;"folderId": 7,<br>&emsp;&emsp;&emsp;&emsp;"name": "폴더 이름",<br>&emsp;&emsp;&emsp;&emsp;"children": []<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"recycleBin": []<br>&emsp;}<br>}| |

세부사항
- `structure`의 경우 _폴더를 이동한 후의 폴더구조_ 를 json트리 형태로 보내줘야함

---

### 픽 이동
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`PUT`|`/api/structures/picks/{pickId}`|픽 이동|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"rootId": `최상위 폴더 id`,<br>&emsp;"recycleBinId": `휴지통 id`,<br>&emsp;"parentFolderId": `이동하려는픽 id`,<br>&emsp;"structure": {<br>&emsp;&emsp;"root": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"id": 2,<br>&emsp;&emsp;&emsp;&emsp;"type": "pick",<br>&emsp;&emsp;&emsp;&emsp;"pickId": 7,<br>&emsp;&emsp;&emsp;&emsp;"name": "픽 이름"<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"recycleBin": []<br>&emsp;}<br>}| |

세부사항
- `structure`의 경우 _픽을 이동한 후의 폴더구조_ 를 json트리 형태로 보내줘야함

---

### 폴더 삭제
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`DELETE`|`/api/structures/folders/{folderId}`|폴더 삭제|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"rootId": `최상위 폴더 id`,<br>&emsp;"recycleBinId": `휴지통 id`,<br>&emsp;"parentFolderId": `이동하려는폴더 id`,<br>&emsp;"structure": {<br>&emsp;&emsp;"root": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"id": 2,<br>&emsp;&emsp;&emsp;&emsp;"type": "folder",<br>&emsp;&emsp;&emsp;&emsp;"folderId": 7,<br>&emsp;&emsp;&emsp;&emsp;"name": "폴더 이름",<br>&emsp;&emsp;&emsp;&emsp;"children": []<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"recycleBin": []<br>&emsp;}<br>}| |

세부사항
- `structure`의 경우 _폴더를 삭제한 후의 폴더구조_ 를 json트리 형태로 보내줘야함

---

### 픽 삭제
|HTTP Method|API Endpoint|Description|
|-|-|-|
|`DELETE`|`/api/structures/picks/{pickId}`|픽 삭제|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"rootId": `최상위 폴더 id`,<br>&emsp;"recycleBinId": `휴지통 id`,<br>&emsp;"parentFolderId": `이동하려는픽 id`,<br>&emsp;"structure": {<br>&emsp;&emsp;"root": [<br>&emsp;&emsp;&emsp;{<br>&emsp;&emsp;&emsp;&emsp;"id": 2,<br>&emsp;&emsp;&emsp;&emsp;"type": "pick",<br>&emsp;&emsp;&emsp;&emsp;"pickId": 7,<br>&emsp;&emsp;&emsp;&emsp;"name": "픽 이름"<br>&emsp;&emsp;&emsp;}<br>&emsp;&emsp;],<br>&emsp;&emsp;"recycleBin": []<br>&emsp;}<br>}| |

세부사항
- `structure`의 경우 _픽을 삭제한 후의 폴더구조_ 를 json트리 형태로 보내줘야함
