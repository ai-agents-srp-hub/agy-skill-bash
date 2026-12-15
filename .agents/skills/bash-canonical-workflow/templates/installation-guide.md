## 💻 설치 안내

저장소의 `utils/scriptctl` 도구를 사용하여 개인 실행 경로(`~/bin`) 또는 시스템 전역 경로에 간편하게 설치할 수 있습니다. 설치 시 연관된 Bash 자동완성 스크립트(`.completion`)와 매뉴얼(`man`) 페이지도 시스템 표준 경로에 자동으로 등록됩니다.

```bash
# 개인 환경 설치 (~/bin, 사용자 자동완성 및 ~/.local/share/man 등록) 
../../utils/scriptctl/scriptctl install --script ./<tool-name> --target local

# 시스템 전역 설치 (/usr/local/bin, /usr/share/bash-completion/completions/ 및 /usr/local/share/man 등록) 
../../utils/scriptctl/scriptctl install --script ./<tool-name> --target global
```
