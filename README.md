# MQTT-WebSocket

[한국어](#한국어) · [English](#english)

## 한국어

같은 와이파이에 있는 사람끼리 브라우저만으로 메시지와 파일(jpg, mp4, pdf 등)을 임시로 주고받고, 세션이 끝나면 모든 메시지와 파일을 지우는 로컬 MQTT 공유 사이트입니다.

**사용법은 [daewongithup.github.io/mqtt-share/guide](https://daewongithup.github.io/mqtt-share/guide/)에 있습니다.** 실행 파일은 [Releases](https://github.com/DaewonGithup/MQTT-WebSocket/releases/latest)에서 받으세요(Node.js 필요).

설계는 [docs/design.md](docs/design.md), 버전별 변경 내용은 [docs/update.md](docs/update.md)를 보세요.

### 개발

```bash
npm install
npm start      # http://localhost:8080
npm test
```

시작할 때 토픽을 정하려면 `TOPIC=우리반 npm start`(macOS·Linux) 또는 `$env:TOPIC="우리반"; npm start`(Windows PowerShell)로 실행합니다. `MQTT-Share.exe`를 다시 만들려면 `launcher\build_exe.bat`을 실행합니다. PowerShell에서 `npm`이 실행 정책 때문에 막히면 `npm.cmd`를 쓰세요.

### 브랜치 규칙 (Gitflow)

| 브랜치 | 용도 | 시작 → 합칠 곳 |
|---|---|---|
| `main` | 출시된 버전. 합칠 때마다 `vX.Y.Z` 태그 | - |
| `develop` | 다음 출시를 위한 개발 통합 | - |
| `feature/이름` | 기능 하나 개발 | `develop` → `develop` |
| `release/X.Y.0` | 출시 전 테스트·수정, 버전 올리기 | `develop` → `main` + `develop` |
| `hotfix/X.Y.Z` | 운영 중 긴급 버그 수정 | `main` → `main` + `develop` |

- 임시 브랜치(feature, release, hotfix)는 PR로 합친 뒤 삭제합니다.
- 커밋 메시지는 `feat:`, `fix:`, `style:`, `docs:`, `test:`, `chore:`로 시작합니다.

---

## English

A local MQTT sharing site where people on the same Wi-Fi exchange messages and files (jpg, mp4, pdf, etc.) temporarily using only a browser. When the session ends, every message and file is deleted.

**User guide (Korean): [daewongithup.github.io/mqtt-share/guide](https://daewongithup.github.io/mqtt-share/guide/).** Download from [Releases](https://github.com/DaewonGithup/MQTT-WebSocket/releases/latest) (Node.js required).

Design: [docs/design.md](docs/design.md). Changes by version: [docs/update.md](docs/update.md).

### Development

```bash
npm install
npm start      # http://localhost:8080
npm test
```

Set the topic at startup with `TOPIC=myroom npm start` (macOS/Linux) or `$env:TOPIC="myroom"; npm start` (Windows PowerShell). Rebuild `MQTT-Share.exe` with `launcher\build_exe.bat`. If PowerShell blocks `npm` through the execution policy, use `npm.cmd`.

### Branch rules (Gitflow)

| Branch | Purpose | From → Merge into |
|---|---|---|
| `main` | Released versions. Tagged `vX.Y.Z` on every merge | - |
| `develop` | Integration for the next release | - |
| `feature/name` | One feature | `develop` → `develop` |
| `release/X.Y.0` | Pre-release testing, fixes, version bump | `develop` → `main` + `develop` |
| `hotfix/X.Y.Z` | Urgent fix for a released version | `main` → `main` + `develop` |

- Temporary branches (feature, release, hotfix) are merged via PR and then deleted.
- Commit messages start with `feat:`, `fix:`, `style:`, `docs:`, `test:`, or `chore:`.
