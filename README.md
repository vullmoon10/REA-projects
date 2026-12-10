# REA — Reverse Engineering Anything

REA는 **Reverse Engineering Anything**의 약자다. 특정 앱 하나의 이름이 아니라, 여러 대상의 구조·규칙·데이터·동작을 관찰하고 분석해 원리를 재구성하는 하나의 상위 프로젝트다.

이 저장소 하나에서 REA의 공통 원칙과 각 대상별 분석·응용 기획을 함께 관리한다. 대상마다 문서를 분리하되, 별도 저장소로 쪼개는 것이 기본 구조는 아니다.

> 이 브랜치는 대화에서 확인된 기획과 아이디어를 정리한다. 문서에 별도 표시가 없는 한 구현 완료를 뜻하지 않는다.

## 저장소 구성

### 공통 기획
- [프로젝트 범위와 원칙](https://github.com/vullmoon10/REA-projects/blob/planning/rea-designs/docs/PROJECT_SCOPE.md)
- [REA 적용 분야 전체 목록](https://github.com/vullmoon10/REA-projects/blob/planning/rea-designs/docs/APPLICATIONS.md)

### 프로젝트 바로가기

| 프로젝트 | 바로가기 |
|---|---|
| 게임·퍼즐 역공학 | [프로젝트 문서 열기](https://github.com/vullmoon10/REA-projects/blob/planning/rea-designs/docs/GAME_PROTOTYPES.md) |
| 체스형 게임 / 쇼다운 | [프로젝트 문서 열기](https://github.com/vullmoon10/REA-projects/blob/planning/rea-designs/docs/CHESS_SHOWDOWN.md) |
| BOJ 문제·노트북 분석 및 로컬 채점 | [프로젝트 문서 열기](https://github.com/vullmoon10/REA-projects/blob/planning/rea-designs/docs/BOJ_APPLICATION.md) |
| Minecraft 레드스톤·명령어 분석 | [REA 분석 문서](https://github.com/vullmoon10/REA-projects/blob/planning/rea-designs/docs/MINECRAFT_APPLICATION.md) · [E-MC-2 저장소](https://github.com/vullmoon10/E-MC-2) |
| C2S 데이터·테크트리 역공학 | [프로젝트 문서 열기](https://github.com/vullmoon10/REA-projects/blob/planning/rea-designs/docs/C2S_APPLICATION.md) |

각 링크는 해당 프로젝트의 기획 문서 또는 관련 저장소로 바로 이동한다. 실행 가능한 데모나 별도 배포 페이지가 확인된 경우에만 그 URL을 추가한다.

## 기록 원칙

- REA의 정식 의미는 **Reverse Engineering Anything**이다. "Real-time Evaluation Assistant"로 해석하지 않는다.
- 공통 프로젝트와 개별 응용을 구분하되, 모두 이 REA 저장소 안에서 관리한다.
- 확정된 내용, 아이디어, 미정 사항, 구현·검증 상태를 구분한다.
- 사용자가 말하지 않은 기능·규칙·수치를 임의로 추가하지 않는다.
- 실제 구현·테스트가 확인되지 않은 기능을 완료된 것으로 표현하지 않는다.
