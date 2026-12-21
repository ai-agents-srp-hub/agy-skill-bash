# <Category Name> Tools

<카테고리 개요 및 목적 설명>

## 📦 제공 도구 목록
| 도구명 | 설명 | 바로가기 |
| :--- | :--- | :--- |
| `<tool-name>` | <도구 핵심 기능 요약> | [README](./<tool-name>/README.md) |

## 📂 디렉토리 구조
```text
.
├── README.md
└── <tool-name>/
    ├── <tool-name>
    ├── <tool-name>.completion
    ├── <tool-name>.purge      # (--purge 지원 도구인 경우)
    ├── man/
    │   └── man1/
    │       └── <tool-name>.1
    └── README.md
```

## 🛠️  공통 설치 안내
```bash
# 개인 환경 설치 예시
../utils/scriptctl/scriptctl install --script ./<tool-name>/<tool-name> --target local
```
