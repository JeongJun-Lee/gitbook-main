# CLAUDE.md — Antigravity → Claude Code 인수인계 문서

- **작성일**: 2026-12-09
- **레포지토리**: `/Users/comseong/n_lm/books/gitbook-main` (`origin`: `https://github.com/JeongJun-Lee/gitbook-main`)
- **총 Antigravity 대화 수 / 스텝 수**: 1건 / 61스텝
- **최근 작업일**: 2026-12-03 (대화 최종 수정일) / 2026-11-29 (최근 Git 커밋일)

---

## 1. 프로젝트 개요

- **목적**: 무료 코딩 교육용 온라인 교재(한국어) 트랙과 무료 도구·라이브러리·자율학습 플랫폼을 안내하는 **GitBook 메인 랜딩(포털) 페이지** 저장소입니다.
- **기술 스택 / 구성**:
  - GitBook Markdown (`README.md`, `SUMMARY.md`)
  - GitBook Liquid/커스텀 태그 문법 (`{% hint %}`, `{% stepper %}`, `{% step %}`, `{% include %}`) 및 HTML `<details>`/`<table>` 마크업
  - GitBook Git Sync 기반 출판 (별도 `package.json`, `pyproject.toml`, 빌드 스크립트 없음)
- **연관 레포지토리 및 워크스페이스 관계**:
  - `/Users/comseong/n_lm/books/gitbook-intro`: 본 레포(`gitbook-main`)의 한국어 콘텐츠를 우즈벡어로 번역하여 만든 GitBook 인트로 레포입니다.
  - 본 레포에서 링크하는 하위 GitBook 교재 및 도구 저장소/문서:
    - 교재: `entry-python`, `pygame_zero-entry_basic`, `python-pygame_zero`, `vibe-coding_basic`, `vibe-coding_advanced`, `entry-arduino`, `python-pico`, `python-esp` (`jjlee.gitbook.io/*`)
    - 연관 라이브러리/도구: `entry-offline`, `mu`, `pgzhelper-rw`, `pylib_neobot`, `picozero_rw`(`picozero-rw`), `espzero`, `OpenTyping`(TezTer), `CodingOn` LMS

---

## 2. 디렉토리 구조 및 핵심 파일

```text
/Users/comseong/n_lm/books/gitbook-main
├── README.md                                  # 메인 랜딩 페이지 (커리큘럼 트랙, 도구 표, 후원 안내)
├── SUMMARY.md                                 # GitBook 목차 정의 (README.md 1개 엔트리)
└── .gitbook/
    ├── includes/
    │   └── undefined.md                       # 후원 QR/배너 이미지 include 블록
    └── assets/
        ├── 카카오 페이 후원(3천원).jpg          # 카카오페이 후원 이미지
        └── 토스 후원하기(3천원).jpg             # 토스 후원 이미지
```

- **[README.md](file:///Users/comseong/n_lm/books/gitbook-main/README.md)**: 전체 193줄. `트랙 공통`, `텍스트 코딩 트랙`, `피지컬 컴퓨팅 트랙`의 단계별 교재 소개와 `코딩교육용 무료 제공 도구들` 표, 후원 혜택 안내 및 `.gitbook/includes/undefined.md` include를 포함합니다.
- **[SUMMARY.md](file:///Users/comseong/n_lm/books/gitbook-main/SUMMARY.md)**: GitBook 사이드바 목차(`* [무료제공 중인 코딩교육용 온라인 북들](README.md)`).
- **[.gitbook/includes/undefined.md](file:///Users/comseong/n_lm/books/gitbook-main/.gitbook/includes/undefined.md)**: 하단 후원 안내 `{% hint style="info" %}` 블록과 `.gitbook/assets/` 이미지 2건 참조.

---

## 3. Antigravity 주요 작업 이력

### Antigravity 대화 이력
- **대화 ID `2bc2ccf2-2ba3-4bb4-b523-0cce43ea3d5d` — *GitBook Repository Translation to Uzbek*** (2026-12-03, 61스텝, 아티팩트 없음)
  - 멀티 레포 작업 세션으로 진행되었으며, 본 레포(`gitbook-main`)는 **우즈벡어 인트로 레포(`/Users/comseong/n_lm/books/gitbook-intro`) 생성을 위한 한국어 원본 소스**로 참조되었습니다. (본 레포 파일 자체는 수정되지 않았습니다.)
  - 같은 대화에서 함께 처리된 연관 레포 작업:
    - `gitbook-intro`: `gitbook-main` 기반 우즈벡어 번역본 구성 및 `gitbook-docs.yaml` 생성·수정(`language: uz`가 GitBook 스키마 enum 오류를 유발해 제거).
    - `espzero`, `picozero_rw`: 한국어/우즈벡어 `gettingstarted.rst`에 각 보드용 GitBook 교재 링크(`jjlee.gitbook.io/*`, `roboticsware.gitbook.io/*`) 안내 추가.

### 최근 Git 커밋 이력 (`main`)
GitBook 웹 에디터의 Change Request 머지(`GITBOOK-24` ~ `GITBOOK-33`) 및 로컬 README 수정이 주를 이룹니다.

- `79e10e6` (2026-11-29) `GITBOOK-33: change request with no subject merged in GitBook` (`README.md`)
- `7626c00` (2026-11-29) `GITBOOK-32: change request with no subject merged in GitBook` (`README.md`)
- `8b4fa63` (2026-11-28) `GITBOOK-31` ~ `1a4d51e` `GITBOOK-27`: `README.md` 반복 편집(GitBook CR 머지)
- `1f4a89d` (2026-11-28) `Update README with text coding track and support info`
- `937e3f8` (2026-11-28) `Restore 'Physical Computing Track' in README`
- `6af31d8` (2026-11-28) `GITBOOK-25`, `6474577` `GITBOOK-24`, `684a0c6` `Initial commit`

---

## 4. 현재 상태 및 이어서 할 작업

- **현재 브랜치**: `main` (로컬 `HEAD` `79e10e6`가 `origin/main`과 동일)
- **Uncommitted 변경사항 (`git status -s`)**:
  - `?? ".gitbook/assets/카카오 페이 후원(3천원).jpg"`
  - `?? ".gitbook/assets/토스 후원하기(3천원).jpg"`
  - **원인 확인**: `git ls-files`에는 두 파일이 이미 NFD 인코딩으로 추적(tracked)되고 있으나, macOS 파일시스템과 Git의 한글 유니코드 정규화(NFD vs NFC) 차이로 인해 동일한 2개 파일이 untracked(`??`)로 중복 표시되는 상태입니다. 실제 디스크상 파일은 2개뿐이며 신규 추가 파일이 아닙니다.
- **미완료 항목 / 향후 작업**:
  - `README.md` 내 미완성 교재 트랙 상태 관리:
    - `엔트리 블록코딩 기반 AI (저술중)` (링크 미연결)
    - `바이브 코딩 중급 (저술중)`
    - `데이터과학과 AI (저술필요)` (링크·설명 비어 있음)
    - `파이썬 기반 ROS (저술필요)` (링크·설명 비어 있음)
  - 본 레포(`gitbook-main`) 내용을 수정할 경우, 우즈벡어 번역본인 `gitbook-intro`와의 내용 동기화 여부를 함께 확인하는 것이 좋습니다.

---

## 5. 개발·빌드·테스트 명령어 및 작업 컨벤션

- **빌드 / 테스트 명령어**: 별도 빌드·패키지 도구(`package.json`, `pyproject.toml`, `Makefile` 등)가 없는 순수 GitBook Markdown 저장소입니다. 변경사항은 Git 원격(`origin/main`) 푸시 후 GitBook Git Sync를 통해 반영됩니다.
- **상태 확인 명령어**:
  ```bash
  git status -s
  git log -n 10 --oneline
  ```
- **작업 시 주의사항 (컨벤션)**:
  1. **GitBook 전용 문법 유지**: `README.md`의 `{% stepper %}`, `{% step %}`, `{% hint style="info" %}`, `{% include ".gitbook/includes/undefined.md" %}` 및 HTML `<details>`/`<table>` 구조를 임의로 일반 Markdown으로 평탄화하면 GitBook 렌더링이 깨질 수 있습니다.
  2. **macOS 한글 파일명 정규화 주의**: `.gitbook/assets/`의 한글 이미지 파일이 `git status`에 untracked로 보일 때 실수로 `git add`하거나 삭제하지 않도록 주의하세요(`git ls-files`로 기존 추적 여부 확인 권장, 필요 시 `git config core.precomposeunicode` 설정 점검).
  3. **GitBook 양방향 동기화 충돌 주의**: 커밋 이력(`GITBOOK-xx`)에서 확인되듯 GitBook 웹 UI에서 직접 수정·머지되는 경우가 있으므로, 로컬 수정 전 반드시 `git pull`로 최신 `origin/main` 상태를 확인하세요.
