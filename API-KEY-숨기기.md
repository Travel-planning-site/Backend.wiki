### 사용법
(1) ```application-API-KEY```에 추가하고 싶은 API KEY를
```키 이름 = 키값```으로 추가한다.
Ex) ```google-api=12345```

(2) Key를 사용하고 싶은 위치에
```@Value("${키 이름}") private String 변수명;```을 추가하여 사용한다.
- 예시는 TestController 참고

---

감춰야할 정보들(예를 들어, DB Id, 비번 등)은 ```application-API-KEY```처럼 파일을 생성하여 ```application.properties```에 ```spring.profiles.include=파일명```으로 추가할 것

---
>참고 링크 : https://miinsun.tistory.com/224