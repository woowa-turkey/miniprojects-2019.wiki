# Rule

## Basic

매일 아침 데일리

- 했던일, 해야할일
- 이슈사항 공유 (삽질 등)

매주 금요일 저녁 회의

- 주말에 해야할 일 공유
- 데모 후 qna에서 나온 이슈사항 정리 (다음주~)

### 프론트

프론트 부분은 도메인 개발한 팀원이 담당

JS 파일 분리해서 사용

## Commit Message

Commit message 참고 : [https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)

한글로 작성.

커밋 단위는 본인 방식대로 하되 추후 유동적으로 조정

## 브랜치 전략

git-flow 사용

각자 개발한 결과를 develop에 PR 보냈을 때 코드리뷰 할 것, 모든 팀원이 Approve 한 경우 develop에 merge.

## 로깅전략

코치 찬스

exception 예외 및 logback-access 로그 작성

## 패키지 구조

패키지 구조 참고 : [https://www.slipp.net/questions/36](https://www.slipp.net/questions/36)

이번 프로젝트에서는 위 페이지에서 2안을 따르기로 결정

## 메서드 컨벤션

참고 : [https://www.slipp.net/questions/79](https://www.slipp.net/questions/79)

### Return이 Entity인 경우

Repository에 맞춰서 메서드 네이밍

### Return이 Dto인 경우

find{Dto명}ById와 같은 방식으로 네이밍

## 코드리뷰

참고 : [http://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html](http://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)

### 규칙

잘한 것에는 아낌없이 칭찬해주기