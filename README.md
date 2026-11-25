<div align="center">
  <img width="160" height="160" alt="보고서 발표판 캐릭터" src="images/logo.png" />
  <h1>AI 블로그 프로젝트 결과 보고서</h1>
  <p><strong>혼자 만든 블로그 프로젝트를 한 편의 보고서(PPT)로 정리해 제출하는 수업 저장소입니다.</strong></p>
  <p>무엇을 만들었는지, 어떤 기술적 고민을 했는지, AI를 어떻게 활용했는지를 담습니다.<br/>
  작성은 Claude로 하는 것이 수업 조건입니다.</p>
</div>

## 개요

| 구분 | 내용 |
|---|---|
| 양식 | <a href="template/">template/개인 프로젝트 소개자료.pptx</a> |
| 작성 단위 | 개인 |
| 작성 도구 | Claude |
| 디자인 | 자유, 목차 5개 항목은 모두 포함 |
| 결과 화면 | 시연 동영상 대신 기능별 스크린샷과 설명 |
| 제출 방법 | `feature/학번` 브랜치에 올리면 제출 완료, Pull Request는 만들지 않음 |
| 제출 파일 | PPT 원본과 PDF 변환본 두 파일, 브랜치 맨 위(루트)에 둠 |
| 파일 이름 | `이름_학번_blog_report.pptx`, `이름_학번_blog_report.pdf` |
| 학번 형식 | `AIGJ_01_번호3자리` (예: `AIGJ_01_099`) |

## 보고서 목차

| 목차 | 내용 |
|---|---|
| 01. 프로젝트 개요 | 주제와 기획 의도, 구현 내용, 개발환경(버전 포함), 시스템 구성도·폴더 구조·ERD, 활용 방안 |
| 02. 프로젝트 구현 범위 | 기능별 완료, 일부 완료, 미구현 |
| 03. 수행 절차 및 방법 | 기획, 설계, 개발, 테스트·배포 단계별 기간과 활동 |
| 04. 수행 경과 | 주요 기능 화면(핵심 기능 3개 이상, 기능당 스크린샷 1~2장과 설명 2~3줄), 기술적 고민, AI 활용 |
| 05. 자체 평가 의견 | 완성도(10점 만점), 잘한 점과 아쉬운 점, 개선할 점, 느낀 점 |

### 기술적 고민

주제마다 적용한 것, 선택한 이유, 구성 방법, 결과와 배운 점 순서로 정리합니다. 주제 예시는 다음과 같습니다.

| 주제 | 내용 |
|---|---|
| CI/CD 파이프라인 | GitHub Actions 등으로 빌드, 테스트, 배포 자동화 |
| Git 브랜치 전략 | Git Flow 또는 GitHub Flow, 브랜치와 커밋 규칙, PR 병합 |
| 명세·문서화 | Spec Kit으로 spec, plan, tasks 정리, README와 API 문서 |
| 설계 | 시스템 구성도, ERD, API, 계층 구조 |
| 테스트·코드 품질 | 테스트 범위, 커버리지, 정적 분석 |
| 트러블슈팅 | 문제, 원인, 해결, 결과 |

### AI 활용

| 단계 | 내용 |
|---|---|
| 사용한 AI 도구 | Claude, Claude Code 등과 각각의 용도 |
| 기획·명세 | 요구사항 정의, Spec Kit 명세 작성 |
| 코드 작성 | AI에게 맡긴 범위와 직접 작성한 범위, 프롬프트 예시 |
| 리뷰·테스트·디버깅 | 코드 리뷰, 테스트 작성, 오류 원인 분석 |
| 작업 환경 설정 | CLAUDE.md, 커스텀 명령, 스킬, MCP |
| 효과와 한계 | 효과, 검증 방법, 주의할 점 |

## 디렉터리 구조

`main` 브랜치에는 양식과 안내만 있고, 제출 파일은 `feature/학번` 브랜치의 루트에 둡니다.

```
ai-blog-report/
├── README.md
├── template/
│   └── 개인 프로젝트 소개자료.pptx    보고서 양식
├── 이름_학번_blog_report.pptx          PPT 원본 (제출 브랜치에만 있음)
└── 이름_학번_blog_report.pdf           PDF 변환본 (제출 브랜치에만 있음)
```

## 제출 방법

```mermaid
flowchart LR
    A["양식 받기<br/>template/"] --> B["Claude로<br/>보고서 작성"]
    B --> C["feature/학번<br/>브랜치 만들기"]
    C --> P["PPT를<br/>PDF로 변환"]
    P --> D["루트에<br/>PPT·PDF 넣기"]
    D --> E["commit & push"]
```

```bash
git clone https://gitlab.com/nayoungjun0327/ai-blog-report.git
cd ai-blog-report
git switch -c feature/AIGJ_01_099            # 본인 학번으로 변경
# 루트에 이름_학번_blog_report.pptx, 이름_학번_blog_report.pdf 추가
git add 이름_학번_blog_report.pptx 이름_학번_blog_report.pdf
git commit -m "AIGJ_01_099 이름 보고서 제출"
git push -u origin feature/AIGJ_01_099
```

PPT를 PDF로 바꾸는 방법은 다음과 같습니다.

| 프로그램 | 방법 |
|---|---|
| PowerPoint (Windows) | 파일, 내보내기, PDF/XPS 문서 만들기, 게시 |
| PowerPoint (Mac) | 파일, 내보내기, 파일 형식 PDF |
| Keynote | 파일, 내보내기, PDF |
| Google 프레젠테이션 | 파일, 다운로드, PDF 문서(.pdf) |

- 변환한 PDF를 열어 글꼴, 잘린 글자, 빠진 이미지를 확인합니다.
- PPT를 고치면 PDF도 다시 변환하고, 같은 브랜치에서 add, commit, push만 다시 합니다.

## 제출 전 확인

- Claude로 보고서를 만들었습니다.
- 첫 페이지(작성요령)를 지웠습니다.
- 표지에 이름, 프로젝트 주제, GitHub·블로그 주소를 적었습니다.
- 5개 목차가 모두 있고, 개발환경에 버전을 적었습니다.
- 주요 기능 스크린샷 3개 이상과 설명을 넣었습니다.
- 기술적 고민과 AI 활용을 단계별로 정리하고 프롬프트·설정 파일 캡처를 넣었습니다.
- 자체 평가에 완성도 점수를 적었습니다.
- PPT와 PDF를 루트에 넣었고, 파일 이름이 `이름_학번_blog_report` 형식입니다.
- `feature/학번` 브랜치에 푸시했습니다.

## 주의할 점

| 하지 않는 것 | 하는 것 |
|---|---|
| `main` 브랜치에 직접 올리기 | `feature/학번` 브랜치에 올리기 |
| 폴더를 만들어 그 안에 넣기 | 브랜치 루트에 PPT와 PDF만 추가 |
| `template/`, `README.md` 수정 | 기존 파일은 그대로 두고 내 파일만 추가 |
| Pull Request 만들기 | 브랜치 푸시만 하기 |
| `feature/aigj_01_099`, `feature/AIGJ-01-099` 같은 브랜치 이름 | `feature/AIGJ_01_099` 형식 (대문자, 밑줄) |
| 시연 동영상 넣기 | 기능별 스크린샷과 설명 |
| PPT나 PDF 한쪽만 내기 | 둘 다 제출 |
