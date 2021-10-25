## 🕰 개발 코어 타임
|시간|활동|
|:---:|:---:|
|10시 ~ 11시| 데일리 스크럼 |
|11시 ~ 13시| 점심시간 (마스터 클래스 포함) |
|13시 ~ 19시| 코어 개발시간(마스터 클래스 포함) |
|19시 ~ 21시| 저녁시간 |
|21시 ~    | 추가 개발시간 및 학습시간 |

## 🚨 Issue
### Issue Label

> ![#a228ef](https://via.placeholder.com/15/a228ef/000000?text=+) 스타일  
> ![#a2eeef](https://via.placeholder.com/15/a2eeef/000000?text=+) 기능   
> ![#e99695](https://via.placeholder.com/15/e99695/000000?text=+) 프론트엔드   
> ![#64EB8A](https://via.placeholder.com/15/64EB8A/000000?text=+) 백엔드  
> ![#e4e669](https://via.placeholder.com/15/e4e669/000000?text=+) 리팩토링  
> ![#d73a4a](https://via.placeholder.com/15/d73a4a/000000?text=+) 버그   
> ![#456356](https://via.placeholder.com/15/456356/000000?text=+) 세팅  

### 이슈 템플릿
```text
## 목적

## 작업 내용
- [ ]

## 주의사항

```

[[GitHub] PR 템플릿, 이슈 템플릿 등록하기 (Pull Request Template, Issue Template)](https://soft.plusblog.co.kr/66)

## 📝 Commit Convention

``` text
# [타입] 제목 최대 50글자 
# —————————
#   [Feat] 기능 (새로운 기능)  
#   [Fix] 버그 (버그 수정) 
#   [Refactor] 리팩토링
#   [Style] 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)
#   [Docs] 문서 (문서 추가, 수정, 삭제)
#   [Chore] 기타 변경사항 (빌드 스크립트 수정 등) 
#   [Test] 테스트 코드 추가
# —————————

# 본문(추가 설명)을 아랫줄에 작성
# —————————
#   제목과 본문은 한국어
#   제목은 명령어로 작성
#   제목 끝에 마침표(.) 금지
#   제목과 본문을 한 줄 띄워 분리하기
#   본문은 “어떻게” 보다 “무엇을“, “왜”를 설명한다.
# —————————

# 꼬릿말(footer)을 아랫줄에 작성 #이슈번호
```

## 🚀 브랜치 전략
- Github flow
- upstream 없이 origin으로 클론 받기
- main 
- dev
- dev를 로컬로 받아와서 여기서 feature/example branch..
- 만약 한 feature를 여러명이 담당하면, feature에서 다시 각자 아이디(ex.J010)로 브랜치 파고, feature에 통합한 후에 pr 보내기.
- pr보낼 때 리뷰어 지정해서 리뷰하고, `Rebase And Merge`하기. 
- feature에서 충돌 생기면...ㅠㅠ로컬에서 해결하기

## 학습
- 모두가 코드를 이해할 수 있도록 wiki에 코드 설명과 학습한 내용 간단히 정리