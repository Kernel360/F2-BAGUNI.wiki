## 개요
rss 피드 데이터를 가져오는 과정에서 `description` 태그의 데이터가 너무 커서 데이터 타입을 고민하게 됨.  
`https://dev.gmarket.com/rss` 사이트에서 제공해주는 `description` 데이터 크기가 상당히 큰 것으로 확인됨.
```java
descriptionLength : 91831
```

## String type size
![image](https://github.com/user-attachments/assets/9120d995-3756-49dd-8726-77f1f17c0390)


- - -
### text type
- Java code
```java
public class RssRawData extends TimeTracking {

	// 요약 설명
	@Column(name = "description", columnDefinition = "text") // nullable
	private String description;
}
```
- log
```java
SQL Error: 1406, SQLState: 22001
Data truncation: Data too long for column 'description' at row 1

Caused by: org.hibernate.exception.DataException: could not execute statement [Data truncation: Data too long for column 'description' at row 1] [insert into rss_raw_data (created_at,creator,description,guid,joined_category,published_at,rss_supporting_blog_id,title,updated_at,url) values (?,?,?,?,?,?,?,?,?,?)]
Caused by: com.mysql.cj.jdbc.exceptions.MysqlDataTruncation: Data truncation: Data too long for column 'description' at row 1
```
text 타입의 경우 최대 65535 byte. utf8 기준(3바이트 문자)으로 21844 글자 저장가능.
데이터의 길이가 너무 길기 때문에 db에 저장이 불가능함.
- - -
### blob type
- Java code
```java
public class RssRawData extends TimeTracking {

	// 요약 설명
	@Column(name = "description", columnDefinition = "blob") // nullable
	private String description;
}
```
- log
```java
SQL Error: 1406, SQLState: 22001
Data truncation: Data too long for column 'description' at row 1

Caused by: org.hibernate.exception.DataException: could not execute statement [Data truncation: Data too long for column 'description' at row 1] [insert into rss_raw_data (created_at,creator,description,guid,joined_category,published_at,rss_supporting_blog_id,title,updated_at,url) values (?,?,?,?,?,?,?,?,?,?)]
Caused by: com.mysql.cj.jdbc.exceptions.MysqlDataTruncation: Data truncation: Data too long for column 'description' at row 1
```
text type과 마찬가지로 blob type도 65536 byte이기 때문에 해당 데이터를 저장할 수 없음.   
큰 데이터를 담을 수 있는 longblob 사용
- - -
### longblob type
- Java code
```java
public class RssRawData extends TimeTracking {

	// 요약 설명
	@Column(name = "description", columnDefinition = "longblob") // nullable
	private String description;
}
```
![image](https://github.com/user-attachments/assets/972b658b-60e1-4eab-bb88-266ae50dcf5f)   
`longblob` 사용하여 `description` 데이터 저장 성공
- - -
## Reference
[MySQL docs - String type size](https://dev.mysql.com/doc/refman/8.4/en/storage-requirements.html)   
[MySQL docs - blob, text](https://dev.mysql.com/doc/refman/8.4/en/blob.html)