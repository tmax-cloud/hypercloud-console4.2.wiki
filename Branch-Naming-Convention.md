### Master

- 제품으로 출시될 수 있는 브랜치
- 태그를 부여하여 버전 표시

### Develop(hc-dev-v4.2)

- 개발용 메인 브랜치: 다음 출시 버전을 개발하는 브랜치

### Feature(hc-dev-v4.2)

- 기능을 개발하는 브랜치
- develop 브랜치로부터 생성
- develop 브랜치로 병합

`feature/module-name`

`feature/module-name/short-description (optional)`

### Issue

- 이슈 처리용 브랜치
- develop, feature 브랜치 중 하나로부터 생성
- 생성된 부모 브랜치로 병합 후 삭제

`issue/<issue number>/short-description`

### Hotfix

- 출시된 버전의 버그를 수정하기 위한 브랜치
- master 브랜치로부터 생성
- master 브랜치, develop 브랜치로 각각 병합 후 삭제

`hotfix/<issue number>/short-description`