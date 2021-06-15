# Team Coco's Rules

### Pull Request 형식
- [Client] / nickname / CRUD: 내용
ex) [Client] / quokka / update: Readme

**Merge는 평일 오전 10시, 오후 6시 하루 두번 규칙적으로 실행 => 발생 할 수 있는 conflict 최소화**<br/>
단, 필요에 의해 팀 내 공지 후 원하는 시간에 merge 가능

### Commit Message 형식
1. Fix
- Fix A
> A를 수정합니다.
- Fix A in B
> B의 A를 수정합니다.
- Fix A to B
> B를 위해 A를 수정합니다.

2. Add
- Add A
> A를 추가합니다.
- Add A for B
> B를 위해 A를 추가합니다.
- Add A to B
> B에 A를 추가합니다.

3. Remove
- Remove A
> A를 삭제합니다.
- Remove A from B
> B에서 A를 삭제합니다.

4. Use
- Use A
> A를 사용합니다.

5. Refactor
- Refactor A
> A를 전면 수정합니다.

6. Simplify
- Simplify A
> A를 단순화 합니다.

7. Update
- Update A to B
> A를 B로 업데이트 합니다.


** 추가설명 필요시 여러 라인으로 줄바꿈하여 작성할 것 ** <br/>
** 한국어 / 영어 혼용 가능 ** <br/>
** Remote dev branch에도 꼭 푸쉬하기 (백업용) ** <br/>
<a href="https://blog.ull.im/engineering/2019/03/10/logs-on-git.html">참고사이트</a> <br/>

### Isuue 형식
[사전조건]
Issue 해결에 필요한 사전 요건 기재
 [절차]
해당 issue가 발현되기 전까지의 flow 기재 

Ex) 
1. 관리자 로그인
2. 대시보드 > 가상리소스 현황 > 작업명 선택
3. 가상화 서비스 > 가상 서버 > 보안그룹 화면 진입
4. 보안그룹명 선택
5. 규칙 수정가능 여부 확인
 [수행결과]
Issue 해결을 위한 실질적인 해결책 기재 

[기대사항]
Issue 해결 후 기대되는 사항 기재

### branch 이름 형식
- feat / login
- fix / readme

### 변수 & 컴포넌트 이름 (camelCase)
- ex) clientLogin, userLogout ...

### 파일 & 생성자 이름 (PascalCase)
- ex) SuperFood, RealBBang ...

### Node & Npm Version
- `node: v14.17.9`
- `npm: v6.14.13`

### Code style synchronization
- Prettier
- ESLint(예정)

### 그 외 규칙
- 평일 10시, 18시 두 차례에 걸쳐 Merge 진행
- 다른 팀원에게 요청 사항이 있는 경우, 디스코드 / 이슈카드 등을 통하여 전달
- 저녁 시간은 18시-20시로 설정
- 50분 코딩, 10분 휴식 권장