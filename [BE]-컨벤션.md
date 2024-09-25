# 코드 컨벤션
## [캠퍼스 핵데이 Java 코딩 컨벤션](https://naver.github.io/hackday-conventions-java/)

- 적용방법 : [링크](https://github.com/naver/hackday-conventions-java/tree/master/rule-config)에서 인텔리제이용 xml(`naver-intellij-formatter.xml`) 다운로드 후 적용

## Dto
- 이름 뒤에 dto/Dto 붙이지 않기
  - UserRequest (O)
  - UserRequestDto (x)
- 기본적으로 Record 타입으로 생성
- Entity -> Dto 변환의 경우 mapper를 사용해 변환 - 멘토링 이후 확정 예정

## Entity
- 이름 뒤에 Entity 붙이지 않기
  - User (O)
  - UserEntity (X)
- 객체 생성 및 변경은 정적 메소드로만 가능
  - `@Builder` `@AllArgsConstructor` `@Setter` 어노테이션 사용 X

## CRUD 메소드 - Service Layer
- 생성 메소드는 create 접두사로 시작
- 조회 메소드는 get 접두사로 시작
  - 단일 객체 조회시 get
  - 객체 리스트 조회시 List 붙이기
    - `List<Pick> getPickListByUser(User user)`
  - 전체 객체 조회시 All 붙이기
    - `List<User> getAllUser()`
- 수정 메소드는 update 접두사로 시작
- 삭제 메소드는 delete 접두사로 시작

# 패키지 구조
```
core/
├── auth/
├── config/
├── exception/
├── model/
|
feature/
└── featureExample/
    ├── controller/
    ├── exception/
    ├── model/
    ├── repository/
    ├── service/
    └── util/
```