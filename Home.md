Welcome to the FUNDY wiki!

## Feature 개발 순서 & Teamplates

새 Feature 개발 시 다음 순서로 페이지를 생성해주시기 바랍니다.

### 1. Wiki 페이지 생성
- <a href="https://github.com/jagajang/FUNDY/wiki/Feature-Develop-Teamplate">Feature Develop Template</a>

### 2. Issue 생성
- 제목 : 개발하려는 항목
- 내용 : `Wiki : [link](Feture 위키 페이지 링크)`
  - Feature 개발이 여러 Wiki 페이지에서 진행된다면 comment로 링크 추가

연관된 기능은 하나의 Issue로 통합해 관리 <br/>
ex) DB 스키마 생성과 DAO 생성은 모두 database 관련 기능이므로 하나의 Issue에서 관리<br/>

### 3. Branch 생성
- 브랜치명 : feature/개발내용
- Issue 생성 시 Issue 전체 내용을 관리하는 feature 추가 (ex. feature/DB)
- Issue를 여러 commit에 걸쳐 구현하는 경우 세부 branch로 구분 (ex. feature/DB_schema, feature/DAO)

### 4. commit message Template
`[CORE-이슈번호] commit한 내용`

### 5. Pull Request
- 세부 feature branch를 push
- 세부 feature branch -> Issue branch -> main 로 차례로 PR
  - Issue branch PR 시 내부 검토
  - main PR 시 전체 검토
```
- 제목 : [CORE-이슈번호] 작업한 내용
- 내용 : 추가한 기능 설명
- Development : 관련 Issue 추가하기
```
## Features

### Developing Features
- <a href="https://github.com/jagajang/FUNDY/wiki/Separate-profiles">Seperate Profiles</a>
- <a href="https://github.com/jagajang/FUNDY/wiki/Make-DB-Schema">Make DB schema</a>
- <a href="https://github.com/jagajang/FUNDY/wiki/Set-Kubernetes-on-local-environment">Set Kubernetes on local environment</a>
- <a href="https://github.com/jagajang/FUNDY/wiki/Make-Authentication-Config">Make Authentication Config</a>

### Developed Features




