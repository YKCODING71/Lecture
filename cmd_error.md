# Windows CLI 설치 및 실행 문제 해결 가이드

## 1. CMD 자체가 정상인지 확인

`Win + R`을 누른 후 `cmd`를 입력합니다.

CMD 창에서 다음 명령어를 실행합니다.

```cmd
echo hello
dir
where cmd
where powershell
```

정상이라면 다음과 같은 경로가 나옵니다.

```text
C:\Windows\System32\cmd.exe
C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
```

## 2. PowerShell 실행 환경 확인

CMD 창에서 다음 명령어를 입력합니다.

```cmd
powershell
```

PowerShell로 전환되면 다음 명령어를 입력합니다.

```powershell
Get-ExecutionPolicy -List
```

만약 PowerShell 스크립트 실행이 차단되어 npm 명령어가 실행되지 않는다면, CMD에서 `npm.cmd`를 사용해 보세요. PowerShell에서 CMD로 돌아가려면 `exit`를 입력합니다.

```cmd
npm.cmd -v
```

학교에서 관리하는 노트북이라면 보안 정책을 임의로 변경하지 않는 것이 좋습니다.

## 3. 환경변수(PATH) 복구

CMD에서 다음 명령어를 입력합니다.

```cmd
echo %PATH%
```

아래 경로들이 포함되어 있는지 확인하세요. Node.js와 Git 경로는 설치 방식에 따라 다를 수 있습니다.

| 경로 | 용도 |
|---|---|
| `C:\Windows\System32` | Windows 기본 명령어 |
| `C:\Windows` | Windows 실행 환경 |
| `C:\Windows\System32\WindowsPowerShell\v1.0` | PowerShell |
| `C:\Program Files\nodejs` | Node.js |
| `%APPDATA%\npm` | npm 전역 패키지 |
| `C:\Program Files\Git\cmd` | Git |

환경변수 수정 방법은 `Win + R` → `sysdm.cpl` → 고급 → 환경 변수 → Path → 편집입니다.

실제 설치된 경로를 확인한 후 누락된 항목만 추가하세요. 기존 경로를 삭제하면 안 됩니다. 변경 후 CMD 창을 닫고 다시 실행합니다.

## 4. Windows 시스템 파일 복구

**CMD와 PowerShell 자체가 비정상적으로 동작하고 시스템 파일 손상이 의심된다면 이 방법을 사용하세요.**

CMD를 관리자 권한으로 실행합니다. 학교 관리 노트북은 관리자에게 문의하세요.

### ① Windows 시스템 구성 요소 복구

```cmd
DISM.exe /Online /Cleanup-Image /RestoreHealth
```

### ② 위 명령이 완료되면 시스템 파일 검사 및 복구

```cmd
sfc /scannow
```

### ③ 노트북 재부팅

Microsoft에서 안내하는 Windows 시스템 파일 복구 방법입니다.

## 5. Node.js 및 CLI 재설치

npm 방식으로 설치하는 경우입니다.

```cmd
node -v
npm -v
git --version
npm ping
```

위 명령어들이 정상적으로 작동하면 CLI를 다시 설치합니다.

### Claude Code

```cmd
npm install -g @anthropic-ai/claude-code
```

### ChatGPT Codex

```cmd
npm install -g @openai/codex
```

### 설치 확인

```cmd
claude --version
codex --version
```

## 6. 문제 해결 순서 정리

1. CMD 및 PowerShell 정상 동작 확인
2. 환경변수 PATH 확인
3. Node.js, npm, Git 정상 동작 확인
4. Windows 시스템 파일 복구 (손상이 의심될 경우)
5. 노트북 재부팅 (시스템 복구를 수행한 경우)
6. Claude Code 및 Codex 설치

CLI라는 별도의 Windows 공통 프로그램이 설치되어 있는 것은 아닙니다. CMD와 PowerShell은 명령어를 실행하는 셸이고, Claude Code와 Codex는 각각 독립된 CLI 프로그램입니다.

**여러 CLI 프로그램이 동시에 설치되지 않는다면 Windows 시스템 파일을 복구하기 전에 PATH와 Node.js, npm 환경부터 확인하는 것을 권장합니다.**
