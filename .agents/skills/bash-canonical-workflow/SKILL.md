---
name: bash-canonical-workflow

# 스킬의 기능(What)뿐 아니라 어떤 상황/사용자 발화에서 트리거되어야 하는지(When to trigger)를 능동적 키워드로 명시하십시오.
description: >-
  Bash 스크립트의 정규화(Canonical) 검토, 디렉토리 구조 재편, 1:1 매핑, 표준 Unix 매뉴얼(man) 페이지 생성 및 README 작성을 수행합니다. "<directory>에 대해서 검토/판단해줘", "<directory>에 대해서 canonical 작업을 해줘", "<file>에 대해서 canonical 작업을 해줘" 요청 시 이 스킬을 활성화하십시오.
version: 1.2.0
author: parkjunhong77@gmail.com
tags: [bash, shellscripts, canonical, automation, cli-tool, scriptctl, man-page]
---

# bash-canonical-workflow

## 1. 개요 (Summary)
`shellscripts` 저장소 내 Bash 스크립트의 체계적인 품질 검토(3단계 분류), 독립 실행형 CLI 도구를 위한 표준 디렉토리 구조 재편(`<canonical-name>/`), 실행 스크립트와 Bash 자동완성(`.completion`) 간의 1:1 정규화, 표준 Unix 매뉴얼(`man`) 페이지 생성, 런타임 생성 자원 자가 정리(`--purge`) 지원 도구에 대한 `<canonical-name>.purge` 사이드카 매니페스트 생성, 그리고 `scriptctl` 기반의 설치 문서화를 일관되게 수행하는 전문 워크플로우를 제공합니다.

## 2. 사용 시점 (When to Use)
- 특정 디렉토리 내 스크립트들의 기능 분석 및 3단계 분류를 요청할 때 (`"<directory>에 대해서 검토/판단해줘"`)
- 디렉토리 내 스크립트들을 일괄적으로 Canonical 하위 디렉토리로 재편하고 매뉴얼(`man`) 및 `README.md`를 구성할 때 (`"<directory>에 대해서 canonical 작업을 해줘"`)
- 특정 단일 스크립트 파일 1개를 지정하여 정규화 및 매뉴얼(`man`) 생성 작업을 수행할 때 (`"<file>에 대해서 canonical 작업을 해줘"`)
- *비대상*: 일회성 단순 Bash 명령어 질의나 일반적인 쉘 문법 확인에는 사용하지 않습니다.

## 3. 사전 요구사항 (Prerequisites)
1. **사전 브리핑 및 사용자 승인 필수**:
   - 스크립트 3단계 분류(유지/스니펫/삭제) 및 `.sh` 확장자 처리 방안은 실제 파일 변경 전 사용자에게 상세 기술 근거를 브리핑하고 반드시 승인을 득한 후 진행하십시오.
2. **호출/참조형 스크립트(`*.sh`) 보호**:
   - `.sh` 확장자를 가진 스크립트는 다른 스크립트가 `source`하거나 호출하는 모듈이므로 원칙적으로 하위 디렉토리 이동 및 확장자 제거 대상에서 제외하고 원래 위치와 파일명을 보존하십시오.
   - 단, 특정 CLI 도구 전용 종속 보조 스크립트인 경우에 한해 해당 부모 도구의 Canonical 디렉토리 내부에 `.sh` 확장자를 유지한 채 함께 배치할 수 있습니다.
3. **디렉토리 생성 이름 충돌 방지**:
   - 스크립트 파일명이 디렉토리명과 동일한 `<canonical-name>`인 경우 `mkdir` 이름 충돌 에러가 발생하므로, 반드시 임시 파일명(`mv <name> <name>.tmp`)으로 변경한 후 디렉토리를 생성하고 이동하십시오.
4. **`scriptctl` 중심의 설치 일원화 및 수동 안내 배제 (엄격 준수)**:
   - 모든 스크립트, 자동완성(`.completion`), 매뉴얼(`man`) 페이지는 `utils/scriptctl/scriptctl`을 통한 설치(`scriptctl install --script ...`)를 기본으로 안내하며, 수동 심볼릭 링크(`ln -s`), 수동 `source`, 구식 `/etc/bash_completion.d/` 복사, 수동 `man` 파일 복사 및 `mandb` 실행 등 수동 설치 안내는 **일절 작성하지 마십시오**.
   - **`sudo` 절대 사용 금지**: `scriptctl`은 내부적으로 `--target global` 옵션을 감지하여 필요한 시점에만 `sudo`를 자체 호출하므로, 시스템 전역 설치 안내 시에도 명령어 앞에 `sudo`를 절대 붙이지 마십시오.
5. **헤더 메타데이터 및 `@title` 정규화**:
   - 스크립트 및 `.completion` 파일 헤더의 `@title` 항목이 없는 경우 신규 추가하고, 기본 템플릿 값(`search files` 등)이거나 실제 기능과 어긋난 경우 실제 역할에 부합하는 내용으로 반드시 개선하십시오.
   - 실행 스크립트 상단에 `Bash Completion Parameter Description`(`Global Reserved Variables`) 섹션이 잘못 포함되어 있다면 제거하십시오.
6. **`man` 매뉴얼 페이지 섹션 분류 및 배치 기준 (`./references/what-is-man-file.md` 참조)**:
   - `./references/what-is-man-file.md` 문서를 참조하여 생성할 매뉴얼 문서의 성격에 맞는 **섹션 번호(Section Number)**를 결정하고 `<canonical-name>/man/man<N>/` 하위에 배치하십시오:
     - **Section 1 (`man/man1/<canonical-name>.1`)**: 사용자가 직접 실행하는 CLI 명령어 (모든 Canonical CLI 도구의 **필수 기본 생성 대상**)
     - **Section 5 (`man/man5/<canonical-name>.conf.5`)**: 전용 설정 파일 포맷 명세 (설정 파일을 사용하는 도구인 경우 선택적 추가)
     - **Section 7 (`man/man7/<canonical-name>-<topic>.7`)**: 보안 정책, 아키텍처, 개념 가이드 문서 (필요 시 선택적 추가)
     - **Section 8 (`man/man8/<canonical-name>.8`)**: 시스템 관리 전용 명령어 (해당 시 적용)
7. **`--purge` 지원 도구 판별 및 `<canonical-name>.purge` 생성 원칙**:
   - 실행 스크립트가 `--purge` 옵션을 제공하는지 확인할 때는 반드시 **정적 코드 파싱 분기(`case "$1" in` 등)와 실제 삭제 로직 확인** 및 **`<canonical-name> --help` 출력(읽기 전용)**을 교차 검증하십시오. (단순 `grep` 오탐 방지)
   - **실실행 절대 금지**: 검증 과정에서 호스트의 실존 설정·인증키·캐시 파일이 삭제될 위험이 있으므로, **`<canonical-name> --purge`를 절대로 실제 실행하지 마십시오**.
   - `--purge` 지원이 확인된 도구에 한해 Canonical 디렉토리에 `<canonical-name>.purge` 파일(`chmod 644`, 실행 권한 금지)을 생성하고, `PURGE_ARGS=--purge` 고정 및 따옴표 없는 순수 `KEY=VALUE` 단일 행 형식을 준수하십시오.
   - `--purge`를 지원하지 않는 도구에는 빈 `.purge` 파일을 생성하지 마십시오.

## 4. 실행 워크플로우 (Execution Steps)

### A. Canonical 작업 검토 및 사전 분석 (`"<directory>에 대해서 검토/판단해줘"`)

1. **검토 대상 선별 (기완료 대상 제외)**
   - 하위 디렉토리 `<canonical-name>/` 내에 4대 표준 산출물인 실행 스크립트(`<canonical-name>`), 자동완성(`<canonical-name>.completion`), 매뉴얼 페이지(`man/man1/<canonical-name>.1`), `README.md`가 모두 완비된 대상은 이미 작업이 완료된 것으로 간주하여 검토 대상에서 제외하십시오.
   - 단, 기존 Canonical 디렉토리라도 `man/` 페이지가 누락되어 있거나, **도구가 `--purge` 옵션을 지원함에도 `<canonical-name>.purge` 파일이 누락된 경우**에는 보완 대상으로 식별하여 보고하십시오.

2. **3단계 스크립트 분류 체계 및 근거 수립**
   - **유지 (개선 포함)**: 이후 'Canonical 작업' 대상 (독립 실행형 CLI 도구로서의 가치, 완성도, 실무 유용성이 있는 경우).
   - **코드 Snippets**: `shellscripts/__.snippets/<category>/` 디렉토리 하위로 이동 권고 (재사용 가능한 쉘 문법/패턴/예제, 특정 프로젝트 종속 샘플 등 독립 CLI 도구로 보기 어려운 경우).
   - **삭제**: 삭제 권고 (기능 중복, 상위 호환 도구로 완전 대체, 가치 부족 등).
   - **상세 근거 제시 필수**: 각 스크립트별로 왜 해당 분류로 판정했는지 기술적/기능적 근거를 자세히 제안하십시오.

3. **사전 브리핑 및 승인 후 진행**
   - 검토 및 분류 결과를 사용자에게 먼저 브리핑하고 확인/승인을 받은 후, 확정된 권장 로드맵에 따라 실제 삭제, 이동, Canonical 정규화 작업을 단계별로 진행하십시오.

---

### B. 디렉토리 단위 Canonical 작업 (`"<directory>에 대해서 canonical 작업을 해줘"`)

1. **작업 대상 분류 및 `.sh` 파일 사전 브리핑**
   - **기본 대상 (독립 실행형 CLI 도구)**: 확장자가 없는 스크립트(`<canonical-name>`)만 Canonical 하위 디렉토리(`<directory>/<canonical-name>/`) 생성·이동 및 매뉴얼(`man`), 개별 `README.md` 작성의 기본 대상으로 삼으십시오.
   - **호출/참조형 스크립트 (`*.sh`) 보호**: `.sh` 확장자를 가진 스크립트는 다른 스크립트가 `source`하거나 호출/참조하는 모듈이므로 원칙적으로 하위 디렉토리 이동 및 확장자 제거 대상에서 제외하고 원래 위치와 파일명을 보존하십시오. (단, 특정 CLI 도구에만 종속된 보조 `.sh` 스크립트인 경우 해당 부모 도구의 Canonical 디렉토리 내부에 `.sh` 확장자를 유지한 채 함께 배치할 수 있으며, 문서화가 필요하면 `<directory>/README.md`에 통합 기술합니다.)
   - **사전 확인 절차**: 작업 대상 `<directory>` 내에 `.sh` 파일이 존재하는 경우, 임의로 이동하거나 확장자를 제거하지 않고 먼저 목록을 분류(호출/참조형 유지 vs 독립 CLI 도구로 전환)하여 사용자에게 브리핑하고 확인받은 뒤 진행하십시오.

2. **하위 디렉토리 생성 및 이동 (충돌 방지 절차)**
   - 확정된 대상 스크립트의 **Canonical Name**으로 하위 디렉토리(`<directory>/<canonical-name>/`) 및 매뉴얼 디렉토리(`man/man1/`)를 생성하고, 스크립트와 자동완성 파일을 이동하십시오:
   ```bash
   mv <tool-name> <tool-name>.tmp
   mkdir -p <tool-name>/man/man1
   mv <tool-name>.tmp <tool-name>/<tool-name>
   [ -f <tool-name>.completion ] && mv <tool-name>.completion <tool-name>/
   ```

3. **파일명 및 내부 참조/헤더 메타데이터 1:1 정규화**
   - 하위 디렉토리 내 파일명을 `<canonical-name>`(실행 스크립트) 및 `<canonical-name>.completion`(Bash 자동완성)으로 1:1 일치시키십시오.
   - `.completion` 파일의 `complete -F` 대상 명령어와 헤더 주석 내 파일명 참조도 `<canonical-name>` 기준으로 정합성을 맞추십시오.
   - **헤더 `@title` 정상화 및 추가**: 기능을 제공하는 스크립트 또는 스크립트의 Bash 자동완성(`.completion`) 파일 상단 헤더에서 `@title` 항목이 없는 경우 신규 추가하고, 이미 존재하는 경우라도 템플릿 기본값(`search files` 등)이거나 스크립트가 실제로 제공하는 기능과 관련이 없는(어긋난) 내용인 경우 실제 기능과 역할에 부합하는 알맞은 내용으로 반드시 개선하십시오.
   - 스크립트 파일 상단에 `Bash Completion Parameter Description`(`Global Reserved Variables`) 섹션이 잘못 포함되어 있다면 제거하십시오.

4. **`man` 매뉴얼 페이지 생성 (`./references/what-is-man-file.md` 및 `./templates/man-page-template.*` 참조)**
   - 각 도구의 하위 디렉토리에 `<directory>/<canonical-name>/man/man1/<canonical-name>.1` 파일을 생성하십시오.
   - 스크립트의 `@title`, `help`/`usage` 출력문, 지원 옵션 및 인자 파싱 로직, 핵심 특징을 추출하여 `./templates/man-page-template.1` 표준 양식(`.TH`, `.SH NAME`, `.SH SYNOPSIS`, `.SH DESCRIPTION`, `.SH KEY FEATURES`, `.SH OPTIONS`, `.SH EXAMPLES`, `.SH COMPLETION`, `.SH SEE ALSO`, `.SH AUTHOR`)에 맞추어 한국어로 상세히 작성하십시오.
   - 도구가 전용 설정 파일을 다루는 경우 `./templates/man-page-template.5` 양식을 기반으로 `man/man5/<canonical-name>.conf.5`를, 별도의 아키텍처/보안 가이드를 필요로 하는 경우 `./templates/man-page-template.7` 양식을 기반으로 `man/man7/<canonical-name>-<topic>.7`을 추가 생성하십시오.

5. **조건부 `<canonical-name>.purge` 파일 생성 (`./templates/purge.template` 참조)**
   - 도구의 CLI 인자 파싱 로직과 `--help` 출력에서 `--purge` 옵션 제공이 교차 확인된 경우, `<directory>/<canonical-name>/<canonical-name>.purge` 파일을 생성하고 권한을 `chmod 644`로 설정하십시오.
   - `PURGE_ARGS=--purge`를 고정 기재하고, `PURGE_SUMMARY=`에는 실제 `--purge` 구현 코드에서 삭제하는 자원(디렉토리·파일·설정 경로)만 1:1 대조하여 따옴표 없는 단일 행으로 작성하십시오.
   - `--purge`를 지원하지 않는 도구에는 `.purge` 파일을 생성하지 마십시오.
   - `--purge` 지원 도구의 경우 `.completion` 후보 목록, `man/man1/<canonical-name>.1`(`\-\-purge`), 개별 `README.md` 파라미터 명세에도 `--purge` 및 삭제 대상 자원 정보가 반영되어 있는지 함께 점검하십시오.

6. **개별 및 상위 `README.md` 작성 규격**
   - **개별 `README.md` (`<directory>/<canonical-name>/README.md`)**: 도구 개요, `✨ 주요 특징`, `⚙️ 파라미터 명세`, `🚀 사용 예시`, `## 💻 설치 안내`(`scriptctl` 기반)를 한국어로 상세히 문서화하십시오.
   - **상위 `README.md` (`<directory>/README.md`)**: 디렉토리 개요, 제공 도구 목록(색인 테이블), 디렉토리 구조도(`man/` 포함), `## 🛠️ 공통 설치 안내`(`scriptctl` 기반)를 한국어로 작성하여 현행화하십시오.

---

### C. 단일 파일 단위 Canonical 작업 (`"<file>에 대해서 canonical 작업을 해줘"`)

1. **대상 파일 확인 및 `.sh` 확장자 처리**
   - 지정된 대상 파일이 `.sh` 확장자를 가진 경우, 독립 실행형 CLI 도구로 전환할 것인지 사용자에게 브리핑하고 확인받은 뒤 확장자를 제거한 `<canonical-name>`을 확정하십시오.
   - 이미 확장자가 없는 경우 해당 파일명을 그대로 `<canonical-name>`으로 사용하십시오.

2. **하위 디렉토리 생성 및 연관 파일 이동**
   - 대상 파일이 위치한 디렉토리 하위에 `<canonical-name>/` 및 `<canonical-name>/man/man1/` 디렉토리를 생성하고, 스크립트 파일과 동일 경로의 연관 자동완성 파일(`<file>.completion`)을 해당 디렉토리로 이동하십시오.
   - 스크립트 파일명과 디렉토리명 충돌 방지를 위해 임시 파일명 변경 후 `mkdir` 및 이동 절차를 준수하십시오:
   ```bash
   # 충돌 방지 파일 이동 및 man 디렉토리 생성 절차
   mv <file> <file>.tmp
   mkdir -p <canonical-name>/man/man1
   mv <file>.tmp <canonical-name>/<canonical-name>
   [ -f "<file>.completion" ] && mv "<file>.completion" <canonical-name>/<canonical-name>.completion
   ```

3. **파일명 및 내부 참조/헤더 메타데이터 1:1 정규화**
   - 하위 디렉토리 내 파일명을 `<canonical-name>`(실행 스크립트) 및 `<canonical-name>.completion`(Bash 자동완성)으로 1:1 일치시키십시오.
   - `.completion` 파일의 `complete -F` 대상 명령어와 헤더 주석 내 파일명 참조도 `<canonical-name>` 기준으로 정합성을 맞추십시오.
   - **헤더 `@title` 정상화 및 추가**: 기능을 제공하는 스크립트 또는 스크립트의 Bash 자동완성(`.completion`) 파일 상단 헤더에서 `@title` 항목이 없는 경우 신규 추가하고, 이미 존재하는 경우라도 템플릿 기본값(`search files` 등)이거나 스크립트가 실제로 제공하는 기능과 관련이 없는(어긋난) 내용인 경우 실제 기능과 역할에 부합하는 알맞은 내용으로 반드시 개선하십시오.
   - 스크립트 파일 상단에 `Bash Completion Parameter Description`(`Global Reserved Variables`) 섹션이 잘못 포함되어 있다면 제거하십시오.

4. **`man` 매뉴얼 페이지 생성 (`./references/what-is-man-file.md` 및 `./templates/man-page-template.*` 참조)**
   - `<parent-dir>/<canonical-name>/man/man1/<canonical-name>.1` 파일을 생성하고, `./templates/man-page-template.1` 규격에 맞추어 도구의 개요, 주요 특징, 옵션 명세, 사용 예시, 자동완성 지원 여부를 작성하십시오.
   - 설정 파일이나 개념 문서화가 추가로 필요한 경우 `./references/what-is-man-file.md` 기준에 따라 `./templates/man-page-template.5`(`man5/*.5`) 및 `./templates/man-page-template.7`(`man7/*.7`)을 활용하여 매뉴얼 파일을 추가하십시오.

5. **조건부 `<canonical-name>.purge` 파일 생성 (`./templates/purge.template` 참조)**
   - 도구의 CLI 인자 파싱 로직과 `--help` 출력에서 `--purge` 옵션 제공이 교차 확인된 경우, `<parent-dir>/<canonical-name>/<canonical-name>.purge` 파일을 생성하고 권한을 `chmod 644`로 설정하십시오.
   - `PURGE_ARGS=--purge`를 고정 기재하고, `PURGE_SUMMARY=`에는 실제 `--purge` 구현 코드에서 삭제하는 자원(디렉토리·파일·설정 경로)만 1:1 대조하여 따옴표 없는 단일 행으로 작성하십시오.
   - `--purge`를 지원하지 않는 도구에는 `.purge` 파일을 생성하지 마십시오.
   - `--purge` 지원 도구의 경우 `.completion` 후보 목록, `man/man1/<canonical-name>.1`(`\-\-purge`), 개별 `README.md` 파라미터 명세에도 `--purge` 및 삭제 대상 자원 정보가 반영되어 있는지 함께 점검하십시오.

6. **개별 `README.md` 작성 및 상위 문서 동기화**
   - `<parent-dir>/<canonical-name>/README.md` 파일을 생성하여 도구 개요, `✨ 주요 특징`, `⚙️ 파라미터 명세`, `🚀 사용 예시`, `## 💻 설치 안내`(`scriptctl` 기반)를 한국어로 상세히 문서화하십시오. (수동 심볼릭 링크 및 수동 source/복사 설정 섹션 배제, `scriptctl` 실행 시 `sudo` 사용 금지 준수)
   - 상위 디렉토리에 `README.md`가 이미 존재하는 경우, 해당 신규 도구 정보를 목록/색인 테이블에 반영하여 현행화하십시오.

## 5. 산출물 및 문서화 표준 (Documentation Standards)

### 5.1 `scriptctl` 상대 경로 계산 기준
문서의 디렉토리 깊이에 맞추어 `scriptctl` 경로를 명확히 지정하십시오:
- **일반 카테고리 내 개별 README** (`shellscripts/<category>/<tool>/README.md`):
  `../../utils/scriptctl/scriptctl`
- **일반 카테고리 상위 README** (`shellscripts/<category>/README.md`):
  `../utils/scriptctl/scriptctl`
- **`utils` 카테고리 자체 도구 개별 README** (`shellscripts/utils/<tool>/README.md`):
  `../../utils/scriptctl/scriptctl` (또는 `../scriptctl/scriptctl`)
- **`utils` 카테고리 상위 README** (`shellscripts/utils/README.md`):
  `./scriptctl/scriptctl`

### 5.2 개별 `README.md`의 `## 💻 설치 안내` 작성 표준
`./templates/installation-guide.md` 파일 내용을 사용합니다.

### 5.3 상위 `README.md` 색인 테이블 작성 표준
`./templates/index-table-guide.md` 파일 내용을 사용합니다.

### 5.4 `man` 매뉴얼 페이지 작성 표준
- **섹션 분류 및 템플릿 매핑** (`./references/what-is-man-file.md` 참조):
  | 섹션 번호 | 대상 분류 | 생성 경로 규격 | 참조 템플릿 | 필수 여부 |
  | :---: | :--- | :--- | :--- | :---: |
  | **1** | 사용자 CLI 명령어 (User Commands) | `man/man1/<canonical-name>.1` | `./templates/man-page-template.1` | **필수** |
  | **5** | 설정 파일 포맷 (File Formats / Config) | `man/man5/<canonical-name>.conf.5` | `./templates/man-page-template.5` | 선택 (설정 파일 존재 시) |
  | **7** | 일반 개념 / 보안 / 아키텍처 가이드 | `man/man7/<canonical-name>-<topic>.7` | `./templates/man-page-template.7` | 선택 (개념 문서 필요 시) |
  | **8** | 시스템 관리 명령어 (Admin Commands) | `man/man8/<canonical-name>.8` | `./templates/man-page-template.1` (`.TH` 섹션 `8`로 변경) | 선택 (시스템 관리 전용 시) |
- **roff 문법 필수 준수 사항**:
  - 옵션 플래그의 하이픈(`-`, `--`)은 반드시 백슬래시로 이스케이프(`\-\-option`, `\-h`)하여 터미널에서 복사·붙여넣기 시 문자가 깨지지 않도록 작성하십시오.
  - 강조 표기는 `\fB볼드 텍스트\fR`(또는 `.B`), `\fI이탤릭/변수\fR`(또는 `.I`) 매크로를 사용하십시오.
  - 코드 블록 및 사용 예시(`.SH EXAMPLES`)는 `.nf`(no-fill)와 `.fi`(fill) 사이에 배치하여 줄바꿈과 들여쓰기가 유지되도록 작성하십시오.

### 5.5 `<canonical-name>.purge` 작성 표준 (조건부)
`./templates/purge.template` 파일 내용을 기준으로 작성합니다.
- **생성 조건**: 실행 스크립트가 `--purge` 옵션을 통한 런타임 생성 자원 자가 정리 기능을 실제로 제공하는 경우에만 생성합니다.
- **파일 포맷**:
  ```ini
  PURGE_ARGS=--purge
  PURGE_SUMMARY=<삭제되는 자원(파일, 설정)의 정보, 예) ~/.sshctl (configuration.conf, masterkey.pem, settings.json)>
  ```
- **세부 작성 규칙**:
  - **따옴표 없는 순수 `KEY=VALUE` 단일 행** 형식을 엄격히 유지하십시오. (줄바꿈, 큰따옴표/작은따옴표 감싸기 금지)
  - **`PURGE_ARGS=--purge` 고정**: 삭제 전 사용자 확인 프롬프트는 외부 호출 측(`sciectl`, `scriptctl` 등)이 `PURGE_SUMMARY`를 표시하여 담당하며, 도구의 `--purge` 단독 호출은 비대화형으로 동작하는 계약을 전제로 합니다.
  - **코드 기반 사실 기재**: `PURGE_SUMMARY`의 경로·파일 목록은 추측하지 말고 실제 `--purge` 삭제 구현 코드에서 추출하여 1:1 일치시켜야 합니다.
  - **파일 권한 및 보안**: 선언적 메타데이터이므로 실행 권한 없이 `chmod 644`로 배치하며, 외부 소비 측에서는 `source`/`eval`이 아닌 순수 `KEY=VALUE` 파서로 읽는 것을 전제로 합니다.

## 6. 검증 기준 (Verification)
- 대상 디렉토리 내에 `<canonical-name>`, `<canonical-name>.completion`, `man/man1/<canonical-name>.1`, `README.md` **4대 표준 산출물**이 모두 존재하는지 확인하십시오.
- 실행 파일에 실행 권한(`chmod +x`)이 올바르게 설정되어 있는지 확인하십시오.
- `.completion` 파일의 `complete -F <함수명> <canonical-name>` 명령어가 실행 스크립트 이름과 일치하는지 확인하십시오.
- 생성된 `man` 페이지가 `man -l <canonical-name>/man/man1/<canonical-name>.1 >/dev/null` 실행 시 문법 오류 없이 정상 파싱되는지 검증하십시오.
- `README.md` 내에 `sudo` 실행 안내 및 수동 심볼릭 링크/소싱/매뉴얼 복사 가이드가 일절 포함되지 않았는지 점검하십시오.
- 스크립트 실행 시 `-h` 또는 `--help` 옵션을 통해 표준 Usage가 정상 출력되는지 확인하십시오.
- `--purge` 옵션을 지원하는 도구인 경우:
  - `<canonical-name>/<canonical-name>.purge` 파일이 존재하고 파일 권한이 `644`(비실행)인지 확인하십시오.
  - 파일 내부에 `PURGE_ARGS=--purge`와 비어 있지 않은 `PURGE_SUMMARY=<삭제 대상 자원>`이 따옴표 없는 단일 행 `KEY=VALUE` 형식으로 작성되어 있는지 확인하십시오.
  - `PURGE_SUMMARY`에 기재된 경로·파일 목록이 실제 `--purge` 코드의 삭제 대상과 일치하는지 확인하십시오.
  - `.completion` 후보 목록, `man/man1/<canonical-name>.1`(`\-\-purge`), 개별 `README.md` 파라미터 명세에 `--purge` 설명이 누락 없이 반영되어 있는지 확인하십시오.
- `--purge` 옵션을 지원하지 않는 도구인 경우 불필요한 `.purge` 파일이 생성되지 않았는지 확인하십시오.

## 7. 주의사항 (Gotchas)
- **`mkdir` 디렉토리 충돌 에러**: 스크립트명과 디렉토리명이 같으므로 임시 파일명(`*.tmp`) 이동 단계를 건너뛰지 마십시오.
- **`man` 페이지 내 하이픈(`-`) 이스케이프 누락**: roff 포맷에서 이스케이프되지 않은 `-`는 유니코드 하이픈(U+2010)으로 렌더링되어 터미널에서 명령어를 복사해 실행할 때 구문 에러를 일으킵니다. 모든 CLI 옵션과 플래그는 반드시 `\-`로 표기하십시오.
- **`.sh` 라이브러리 보존**: 라이브러리/공통 모듈 역할을 하는 `.sh` 파일을 함부로 CLI 도구로 전환하거나 확장자를 제거하지 마십시오.
- **상위 색인 동기화 누락**: 단일 파일 작업(C) 완료 후에도 상위 디렉토리에 `README.md`가 존재한다면 색인 테이블에 반드시 추가해야 합니다.
- **검증 중 `--purge` 실실행 절대 금지**: `--purge` 지원 여부나 동작을 확인하기 위해 `<canonical-name> --purge`를 직접 실행하면 현재 호스트의 실존 설정·키·캐시 파일이 삭제될 수 있습니다. 반드시 정적 코드 분석과 `--help` 출력으로만 판별하십시오.
- **`PURGE_SUMMARY` 추측 기재 및 따옴표·줄바꿈 혼입 금지**: `PURGE_SUMMARY`에는 실제 `--purge` 코드가 삭제하는 자원만 정확히 기재하고, 따옴표로 감싸거나 여러 줄로 분리하지 마십시오.
