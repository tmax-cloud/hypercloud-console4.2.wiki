# Format of the commit message
[{TITLE}](#TITLE)  
  
[{DESC}](#DESC)  
[{IMS}](#IMS)

## TITLE
- **patch note에 적용 될 commit log이면 TITLE에 [patch]를 포함 시킨다.**
- [feat] : 새 기능 추가
- [bugfix] : 버그 수정 이슈
- [refactor] : Code refactoring 수정 사항
- [docs] : README나 주석 등에 대한 수정
- [test] : 제품에 영향이 없는 test code
- [chore] : cmake, config file 등에 대한 수정

## DESC
- 해당 commit에 대한 자세한 설명을 기록

## IMS
- IMS 이슈 번호 표기(없을 경우 N/A 표기)

### example)

```
[feat][patch] edit 기능 추가

file storage edit 기능 추가
IMS:16859
```

```
[bugfix][patch] edit 안되는 버그 수정

IMS:16859
```