# 프로젝트 이름 Frontend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Frontend Repository](여기에_프론트엔드_레포_URL_삽입)

<br />

## 목차
> - [설계 문서](#설계-문서)
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [사용 라이브러리](#사용-라이브러리)
> - [디자인 시스템](#디자인-시스템)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)
> - [테스트 전략](#테스트-전략)

<br />

## 설계 문서
1. 기술 스택 선정 문서

   [노션에서 보기](https://www.notion.so/2e1c2d61e3c780759bc4e04d4b57aa28?source=copy_link)

   [깃허브 위키에서 보기](https://github.com/100-hours-a-week/14-team-DojangKok-fe/wiki/%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D-%EC%84%A0%EC%A0%95-%EB%AC%B8%EC%84%9C)

2. 유저 플로우 차트 문서

   [draw.io에서 보기](https://drive.google.com/file/d/10Lj-NtDjYQfTVVgAsMzygCIIvPjbaE7R/view?usp=sharing) 

   [노션에서 보기](https://www.notion.so/2e7c2d61e3c78046a281dfc2e1322b54?source=copy_link)

   [깃허브 위키에서 보기](https://github.com/100-hours-a-week/14-team-DojangKok-fe/wiki/%ED%94%8C%EB%A1%9C%EC%9A%B0%EC%B0%A8%ED%8A%B8)

3. 도메인 별 테크 스펙 문서
   
   - 공통 테크 스펙

      [노션에서 보기](https://www.notion.so/FE-2e8c2d61e3c78052b7dbfd3a0ddb9bf9?source=copy_link)
 
      [깃허브 위키에서 보기](https://github.com/100-hours-a-week/14-team-DojangKok-fe/wiki/%EA%B3%B5%ED%86%B5-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99-%EB%AC%B8%EC%84%9C)

   - 인증 도메인 테크 스펙

      [노션에서 보기](https://www.notion.so/FE-2e9c2d61e3c780c68c7fd2e3a1cbaf2a?source=copy_link)
 
      [깃허브 위키에서 보기](https://github.com/100-hours-a-week/14-team-DojangKok-fe/wiki/%EC%9D%B8%EC%A6%9D-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99-%EB%AC%B8%EC%84%9C)

   - 쉬운 계약서 도메인 테크 스펙

      [노션에서 보기](https://www.notion.so/FE-2e9c2d61e3c780fca2f9eeb2932c20cd?source=copy_link)
 
      [깃허브 위키에서 보기](https://github.com/100-hours-a-week/14-team-DojangKok-fe/wiki/%EC%89%AC%EC%9A%B4-%EA%B3%84%EC%95%BD%EC%84%9C-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99-%EB%AC%B8%EC%84%9C)


## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 |

<br />

## 컨벤션 룰
### 코드 컨벤션 (Prettier & ESLint)
**네이밍 규칙**
| 항목 | 케이스 규칙 |
|-----|----------|
| 폴더명, 파일명, 변수 및 함수명, 서버 응답 데이터 | camelCase |
| 컴포넌트명 | PascalCase |

**Prettier**
| 옵션 | 값 | 설명 |
|-----|---|-----|
| trailingComma |  |  |
| tabWidth |  |  |
| semi |  |  |
| singleQuote |	 |  |
| bracketSpacing |  |  |
| jsxBracketSameLine |  |  |
| printWidth |  |  |

**ESLint**
| 항목 | 설정 내용 |
|-----|--------|
| 기본 설정 |  |
| TypeScript 설정 |  |
| 글로벌 환경 |  |
| 무시 폴더 |  |
| 플러그인 |  |
| 커스텀 룰 |  |

### 깃 브랜치 전략
**기본 브랜치**
| 브랜치 | 설명 |
|------|-----|
| main |  |
| dev |  |

**작업 브랜치 네이밍 규칙**
| 브랜치 타입 | 네이밍 패턴 |
|----------|----------|
| 기능 추가 | feature/#이슈번호 |
| 버그 수정 | bug/#이슈번호 |
| 리팩토링 | refactor/#이슈번호 |

### 커밋 메세지
| 커밋 유형 | 설명 |
| --- | --- |
| feat |  |
| fix |  |
| docs |  |
| style |  |
| refactor |  |
| test |  |
| chore |  |
| design |  |
| comment |  |
| rename |  |
| remove |  |
| BREAKING CHANGE |  |
| HOTFIX |  |

### PR 컨벤션
예시: Feature - 메인 페이지 UI 구현
| 태그 | 의미 | 설명 |
| --- | --- | --- |
| 코드 구조 개선 | |  |
| 성능 개선 | |  |
| 코드/파일 제거 | |  |
| 버그 수정 | |  |
| 긴급 수정 | |  |
| 기능 추가 | |  |
| UI/스타일 수정 | |  |
| 변경 사항 되돌리기 | |  |
| 브랜치 병합 | |  |
| 주석 추가/수정 | |  |
| DB 관련 변경 | |  |

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## 사용 라이브러리

| 라이브러리 | 역할 / 설명 |
|------------|------------------|
| 예시 라이브러리명 | 설명 작성 |
|  |  |
|  |  |

<br />

## 디자인 시스템
- [1. 컬러 시스템](링크)
- [2. 폰트 시스템](링크)
- [3. 컴포넌트 구조](링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 구성 내용 작성

<br />

## 코드 품질 관리 도구
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| 도구명 |  |  |
|  |  |  |

<br />

## 테스트 전략
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| 도구명 |  |  |
|  |  |  |
