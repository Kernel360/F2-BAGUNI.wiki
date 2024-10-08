
| HTTP Method | API Endpoint                 | Description                                                    |
|-------------|------------------------------|----------------------------------------------------------------|
|`POST`|`/api/folders/`|폴더 생성|

|요청예시|응답예시|
|-|-|
|{<br>&emsp;"name" : "폴더이름"<br>}|{<br>&emsp;"id" : 1,<br>&emsp;"name" : "폴더이름",<br>&emsp;"parentFolderId" : null,<br>&emsp;"userId" : 1<br>}|

세부사항
- 현재 생성된 폴더는 임시폴더이므로 `PUT` `/api/structures/folders`를 호출하여 적절한 폴더 밑으로 이동시킨후 사용 가능
- 폴더이름이 중복되면 예외발생


| 요청 예시 | 응답 예시 |
| --- | --- |
| ```json { "name": "폴더이름" } ``` | ```json "\n" { "id": 1, "name": "폴더이름", "parentFolderId": null, "userId": 1 } ``` |
