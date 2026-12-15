---
name: bashscripts-catalog-workflow
description: |
  `$SHELL_SCRIPTS_GITHUB_DIRECTORY` 내 특정 디렉토리(<xxx>)에 포함된 Canonical Bash 스크립트 도구들을 스캔하여 카탈로그 파일(`env/catalogs/<xxx>.catalog`)을 생성하고 `env/catalogs/catalogs.ini`에 등록하는 Antigravity 스킬입니다.
  다음과 같은 사용자 요청 시 반드시 이 스킬을 활성화하십시오:
  - "<xxx> 디렉토리를 카탈로그로 등록해 줘."
  - "<xxx> 디렉토리를 catalog로 등록해 줘."
  - "<xxx> directory를 카탈로그로 등록해 줘."
  - "<xxx> directory를 catalog로 등록해줘."
version: 1.0.0
author: parkjunhong77@gmail.com
tags: [bash, shellscripts, catalog, sciectl, automation]
---

# Bash Scripts Catalog 등록 워크플로우 (`bashscripts-catalog-workflow`)

## 1. 개요 (Summary)
- `$SHELL_SCRIPTS_GITHUB_DIRECTORY/<xxx>` 디렉토리 하위에 구성된 Canonical Bash 스크립트 도구들을 식별하여 카탈로그 정의 파일(`$SHELL_SCRIPTS_GITHUB_DIRECTORY/env/catalogs/<xxx>.catalog`)을 생성합니다.
- 생성된 카탈로그 메타데이터를 전체 카탈로그 인덱스 파일인 `$SHELL_SCRIPTS_GITHUB_DIRECTORY/env/catalogs/catalogs.ini` 하단에 등록합니다.

## 2. 사용 시점 (When to Use)
사용자가 특정 디렉토리(`<xxx>`)를 카탈로그(Catalog)로 등록하도록 요청할 때 이 스킬을 즉시 실행하십시오.
- **대표 트리거 표현**:
  - `<xxx> 디렉토리를 카탈로그로 등록해 줘.`
  - `<xxx> 디렉토리를 catalog로 등록해 줘.`
  - `<xxx> directory를 카탈로그로 등록해 줘.`
  - `<xxx> directory를 catalog로 등록해줘.`

## 3. 사전 요구사항 (Prerequisites)

### 3.1. 필수 환경변수 검증 (`$SHELL_SCRIPTS_GITHUB_DIRECTORY`)
- 카탈로그가 등록되는 최상위 경로는 반드시 환경변수 `$SHELL_SCRIPTS_GITHUB_DIRECTORY`를 사용합니다.
- **작업 시작 전 가장 먼저 `$SHELL_SCRIPTS_GITHUB_DIRECTORY` 환경변수가 설정되어 있는지 확인하십시오.**
  ```bash
  echo "${SHELL_SCRIPTS_GITHUB_DIRECTORY:-}"
  ```
- **환경변수가 없는 경우 (미설정 또는 빈 문자열)**:
  - 어떠한 파일 생성이나 수정 작업도 진행하지 말고 **즉시 작업을 중단**하십시오.
  - 사용자에게 `$SHELL_SCRIPTS_GITHUB_DIRECTORY` 환경변수의 부재를 알리고, **반드시 해당 환경변수를 등록한 후에 AI Agent를 재실행할 것을 요청**하십시오.
  - **안내 메시지 예시**:
    > 현재 시스템 환경에 `$SHELL_SCRIPTS_GITHUB_DIRECTORY` 환경변수가 설정되어 있지 않습니다.
    > 카탈로그 등록 작업을 수행하려면 `~/.bashrc` 등에 `export SHELL_SCRIPTS_GITHUB_DIRECTORY="/path/to/shellscripts"`를 등록하신 후 **AI Agent를 재실행**해 주시기 바랍니다.

### 3.2. 대상 디렉토리 확인
- `$SHELL_SCRIPTS_GITHUB_DIRECTORY/<xxx>` 디렉토리가 실제로 존재하는지 확인합니다. (`<xxx>`는 경로가 아닌 디렉토리 이름(basename) 기준으로 처리합니다.)
- `$SHELL_SCRIPTS_GITHUB_DIRECTORY/env/catalogs/` 디렉토리 및 `catalogs.ini` 파일의 존재 여부를 확인합니다.

## 4. 실행 워크플로우 (Execution Steps)

### Step 1: `<xxx>` 디렉토리 내 Canonical 도구 탐색
1. `$SHELL_SCRIPTS_GITHUB_DIRECTORY/<xxx>` 하위 디렉토리를 스캔하여 Canonical 구조(`<xxx>/<canonical-name>/<canonical-name>` 실행 스크립트가 존재하는 하위 디렉토리)를 만족하는 도구 목록을 알파벳 순으로 추출합니다.
   - 단순 문서(`README.md`), 공통 라이브러리(`*.sh`), 매뉴얼 폴더(`man/`) 등 독립 CLI 도구가 아닌 항목은 제외합니다.
2. 추출된 도구 이름 목록(`canonical-name`)과 Canonical 경로 목록(`<xxx>/<canonical-name>`)을 구성합니다.
   - 예시 (`<xxx>`가 `git`이고 내부에 `git- squash`, `git-branch-clean`, `git-log-view`, `git-tag-sync`가 있는 경우):
     - 도구 이름 목록: `git-branch-clean`, `git-log-view`, `git-squash`, `git-tag-sync`
     - Canonical 경로(`TOOLS`): `git/git-branch-clean,git/git-log-view,git/git-squash,git/git-tag-sync`

### Step 2: 카탈로그 파일 생성 (`$SHELL_SCRIPTS_GITHUB_DIRECTORY/env/catalogs/<xxx>.catalog`)
1. 카탈로그 파일은 `$SHELL_SCRIPTS_GITHUB_DIRECTORY/env/catalogs/<xxx>.catalog` 경로에 생성합니다 (`templates/catalog.template` 참조).
2. **카탈로그 파일 템플릿**:
   ```ini
   # ==============================================================================
   # Catalog Metadata
   # ==============================================================================
   CATALOG_ID=
   CATALOG_TITLE=
   CATALOG_DESC=
   INCLUDES=

   # ==============================================================================
   # 3. CLI Tools (<category>/<canonical-name>, 콤마 구분, default-server 상속 포함)
   # ==============================================================================
   TOOLS=
   ```
3. **속성 작성 규칙**:
   - `CATALOG_ID`: `<xxx>` 디렉토리 이름을 그대로 작성합니다. (예: `CATALOG_ID="installer"` 또는 `CATALOG_ID=installer` — 기존 `env/catalogs/*.catalog` 컨벤션에 맞추어 큰따옴표(`"..."`)로 감싸는 것을 권장하되, `catalogs.ini`와 일관성을 유지합니다.)
   - `CATALOG_TITLE`: `<xxx> 관련 기능 제공`으로 작성합니다.
   - `CATALOG_DESC`: 디렉토리에 포함된 도구 이름을 **최대 3개까지** 나열(콤마 `, `로 분리)하며, 끝에 ` 외 기능을 제공합니다.`를 붙입니다.
     - 예시 (도구가 3개 이상일 때): `script1, script2, script3 외 기능을 제공합니다.`
     - 예시 (도구가 2개일 때): `script1, script2 외 기능을 제공합니다.`
     - 예시 (도구가 1개일 때): `script1 외 기능을 제공합니다.`
   - `INCLUDES`: 별도 상속 요청이 없으면 빈 값(`INCLUDES=""` 또는 `INCLUDES=`)으로 둡니다.
   - `TOOLS`: 식별된 모든 도구의 Canonical 경로(`<xxx>/<canonical-name>`)를 기재합니다. 여러 개인 경우 콤마(`,`)로 구분합니다. (예: `installer/install-claude,installer/install-codex`)

### Step 3: `catalogs.ini` 파일에 카탈로그 섹션 추가
1. `$SHELL_SCRIPTS_GITHUB_DIRECTORY/env/catalogs/catalogs.ini` 파일의 **맨 끝**에 `<xxx>.catalog` 정보를 추가합니다 (`templates/catalog-ini.template` 참조).
2. **정보 템플릿**:
   ```ini
   [<xxx>]
   title={<xxx>.catalog 의 CATALOG_TITLE 값을 그대로 작성}
   description={<xxx>.catalog 의 CATALOG_DESC의 값을 그대로 작성}
   catalog_file=<xxx>.catalog
   ```
   - `title=` 및 `description=` 값에는 `<xxx>.catalog`의 `CATALOG_TITLE`, `CATALOG_DESC` 값(따옴표 제외 순수 텍스트)을 **토씨 하나 틀리지 않고 동일하게** 작성합니다.
   - `catalog_file=` 값에는 `<xxx>.catalog`를 작성합니다.

## 5. 검증 기준 (Verification)
작업 완료 후 다음 항목을 반드시 검증하십시오:
1. `$SHELL_SCRIPTS_GITHUB_DIRECTORY/env/catalogs/<xxx>.catalog` 파일이 정상 생성되었으며, `CATALOG_ID`, `CATALOG_TITLE`, `CATALOG_DESC`, `INCLUDES`, `TOOLS` 항목이 모두 템플릿 규격에 맞게 채워졌는지 확인합니다.
2. `TOOLS`에 기재된 각 `<xxx>/<canonical-name>` 경로에 대해 `$SHELL_SCRIPTS_GITHUB_DIRECTORY/<xxx>/<canonical-name>/<canonical-name>` 파일이 실제로 존재하는지 확인합니다.
3. `$SHELL_SCRIPTS_GITHUB_DIRECTORY/env/catalogs/catalogs.ini` 파일 끝에 `[<xxx>]` 섹션이 추가되었고, `title`, `description` 값이 `<xxx>.catalog`의 `CATALOG_TITLE`, `CATALOG_DESC` 값과 정확히 일치하는지 확인합니다.

## 6. 주의사항 (Gotchas)
- **환경변수 임의 추론 금지**: `$SHELL_SCRIPTS_GITHUB_DIRECTORY` 환경변수가 비어 있을 때 현재 작업 디렉토리(`pwd`)나 임의의 경로로 대체하여 실행하지 마십시오. 반드시 사용자에게 환경변수 등록 및 AI Agent 재실행을 안내하고 중단해야 합니다.
- **중복 등록 방지**: `catalogs.ini`에 이미 `[<xxx>]` 섹션이 존재하거나 `<xxx>.catalog` 파일이 이미 존재하는 경우, 덮어쓰기 전에 기존 항목과의 차이점을 사용자에게 먼저 보고하고 확인을 받으십시오.
- **`catalogs.ini` 포맷 준수**: `catalogs.ini`에서는 값 양끝에 큰따옴표(`"`)를 붙이지 않고 순수 문자열만 기재합니다 (`title=<xxx> 관련 기능 제공`).
