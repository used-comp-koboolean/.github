# Component Projects

조직 내 공통 컴포넌트 검증/관리 목적의 프론트엔드-백엔드 연계 프로젝트 안내입니다.

## 프로젝트 구성

- Frontend (Vue): `https://github.com/used-comp-koboolean/vue-project`
- Backend (Spring): `https://github.com/used-comp-koboolean/spring-project`

## 운영 목적

- 사내 서비스에서 사용하는 컴포넌트를 표준화하고 재사용성 향상
- 프론트 단독 검증을 넘어 API 연동까지 포함한 통합 검증 기반 확보
- 기능 추가 이력 및 버전 기준을 프로젝트 단위로 명확히 관리

## 권장 사용 방식

1. `spring-project` 실행 후 API 서버 기동
2. `vue-project`에서 컴포넌트 화면 및 API 연동 시나리오 검증
3. 변경 사항 발생 시 각 저장소 README의 버전/기능 목록 동기화

## 버전 관리 원칙

- Vue 버전은 사내 기준 버전에 맞춰 고정 관리
- 핵심 라이브러리 버전 변경 시 README에 즉시 반영
- 기능 추가 시 "추가 기능 목록" 섹션에 항목 누적 기록

## 참고

- `vue-project` README: 프론트 실행 방법, 버전 정보, 기능 목록 관리
- `spring-project` README: 백엔드 실행 방법, API/환경 설정 정보
