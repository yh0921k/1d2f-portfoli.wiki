***
**Commit 메시지에서 사용할 카테고리**   
`[add] : 문서 파일 및 소스 파일의 첫 추가`   
`[mod] : 문서 파일 및 소스 파일의 수정`   
`[rm]  : 문서 파일 및 소스 파일의 삭제`   
`[mov] : 문서 파일 및 소스 파일의 이동`   
`[merge] : 충돌 상활 발생 시 해결 후 사용`
***
**Commit 메시지 작성 format**
```
[type] subject
(empty line)
body
(empty line)
footer
```
***
**Commit 메시지 작성 예시**
```
[mod] url 처리 방식 변경

- ServerApp.java의 url 처리 코드를 변경한다.
- 기존의 String 클래스를 사용하여 처리하던 코드를 정규표현식으로 변경

Resolves : #1234
See also : #4567, #890
```
***