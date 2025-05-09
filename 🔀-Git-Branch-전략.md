# 🌿 Git Branch 전략

팀의 일관된 Git 사용을 위한 **브랜치 네이밍 규칙**, **작업 플로우**, **충돌 대응 및 최신화 기준**을 통합한 실전 가이드입니다.

---

## 🛫 작업 시작 전 체크리스트

작업 전 다음 항목을 반드시 점검합니다:

| 항목 | 설명 | 체크 |
|------|------|------|
| 🔄 `develop` 최신화 | `git checkout develop` → `git pull origin develop` |
| 🌿 기능 공용 브랜치 최신화 | `git checkout feat/12/작업명` → `git pull --rebase origin develop` → `git push origin feat/12/작업명` (담당자 수행) |
| 📍 브랜치 생성 위치 | GitHub 이슈에서 `Create branch` 사용 (로컬 생성 금지) |
| ⛳ 로컬 체크아웃 | `git fetch origin` → `git checkout yujun/feat/13` |
| 🧷 네이밍 규칙 준수 | 브랜치명/커밋/PR 모두 규칙에 따라 작성 |

---

## 🔤 브랜치 타입 약어

| 타입     | 설명                       | 예시                |
|----------|----------------------------|---------------------|
| `feat`   | 기능 추가                  | `feat/21`           |
| `bug`    | 버그 수정                  | `yujun/bug/22`      |
| `hotfix` | 긴급 패치 (운영 이슈)      | `yujun/hotfix/52`   |
| `refac`  | 리팩토링                   | `jiwon/refac/30`    |
| `chore`  | 빌드, 설정, 의존성 관리 등 | `chore/41`          |
| `docs`   | 문서 수정 및 추가          | `docs/50`           |

---

## 📝 커밋 / 이슈 / PR 규칙

### ✅ 이슈 제목

> 브랜치타입: 작업 설명  
예: `feat: 로그인 기능 구현`, `bug: 로그인 실패 시 오류`

### ✅ 서브이슈 제목

> sub_브랜치타입: 작업 설명  
예: `sub_feat: 로그인 기능 구현`

### ✅ 커밋 메시지

> 브랜치타입(작업명): 설명 (#이슈번호)  
예: `feat(login): 로그인 UI 구현 (#13)`

### ✅ PR 제목

> [브랜치타입]: 작업 설명 (#이슈번호)  
예: `[feat] 로그인 기능 구현 (#13)`

---

## 🧹 브랜치 관리 규칙

- [x] **develop에는 직접 push 금지** — 항상 PR을 통해 병합
- [x] 모든 브랜치는 **관련 이슈 번호 포함**
- [x] 서브 브랜치는 기능 브랜치에 PR, 기능 브랜치는 develop에 PR
- [x] 병합 완료 시 로컬/원격 브랜치 모두 삭제
- [x] 기능 브랜치는 **항상 develop 기준 최신화 유지**
- [x] 서브 브랜치 PR 전 기능 브랜치 최신화 확인 필수

---

## 🗂️ 브랜치 작업 실전 플로우

### 1️⃣ 기능 단위 이슈 생성 → 기능 브랜치 생성

- GitHub 이슈에서 `feat/12/작업명` 브랜치 생성
- 이 브랜치는 **공용 병합 대상**, 직접 작업하지 않음

### 2️⃣ 서브 이슈 생성 → 브랜치 생성 및 체크아웃

- GitHub 이슈에서 `Create branch`로 `yujun/feat/13` 생성  
- 로컬에서:

```bash
git fetch origin
git checkout yujun/feat/13
```

### 3️⃣ 서브 브랜치 작업

```bash
git add .
git commit -m "feat(login): 로그인 UI 작업 (#13)"
git push origin yujun/feat/13
```

> 기능 브랜치에 반영된 최신 작업 내용을 서브 브랜치에 적용하여 충돌을 사전에 방지

### 4️⃣ 기능 브랜치로 PR 전 최신화

```bash
git fetch origin
git checkout feat/12/작업명
git pull --rebase origin feat/12/작업명
git push origin feat/12/작업명
```

### 5️⃣ 기능 완료 → develop에 PR

```bash
git checkout feat/12/작업명
git pull --rebase origin develop
```

### 6️⃣ 병합 후 브랜치 정리

```bash
git branch -d yujun/feat/13
git push origin --delete yujun/feat/13
```

---

## 🔄 git pull --rebase origin develop 중 발생 가능한 상황 (자세한 가이드)

### ✅ 정상 완료 케이스

```bash
git pull --rebase origin develop
# Successfully rebased and updated
```

### ⚠️ 충돌 발생

```diff
<<<<<<< HEAD
Text('로그인 성공'),
=======
Text('Welcome, user!'),
>>>>>>> abc123
```

**해결 방법**: 원하는 코드만 남기고 나머지 conflict 마커(`<<<<<`, `=====`, `>>>>>`)는 모두 삭제 후:

```bash
git add .
git rebase --continue
```

**실패 시**:

```bash
git rebase --abort
```

---

### 📎 앞으로 충돌 또는 오류 상황 발생 시 기록 가이드

> 오류 발생 시, 아래 형식으로 **AI에게 해결 요청 후** 팀 문서에 아래처럼 추가합니다.

```md
### 🔧 오류명 또는 상황 요약

- **발생 위치**: 예) `lib/home_screen.dart`, `git rebase 중`
- **오류 메시지**: 전체 또는 핵심 메시지 복사 붙여넣기
- **상황 설명**: 어떤 작업 중 어떤 맥락에서 발생했는지 (ex. PR 보내기 직전 rebase 수행 중)
- **오류 원인**: 왜 발생했는지, 추정 원인까지 상세 기술
- **해결 방법**: 적용한 명령어나 수동 조치 방식
- **해결 방법에 대한 주의사항**: 잘못 사용 시 어떤 부작용이 있을 수 있는지, 대안 방법 등
- **향후 대응 팁**: 이와 유사한 상황이 다시 생긴다면 어떻게 선제적으로 방지할 수 있는지
```

---

## 📂 기타 오류 상황 정리 (예시)

### 🔧 git push 시 reject 오류 (`non-fast-forward`)

- **발생 위치**: `origin/main` 브랜치 푸시 시
- **오류 메시지**:
  ```
  ! [rejected]        main -> main (non-fast-forward)
  error: failed to push some refs to 'origin/main'
  ```
- **상황 설명**: 다른 개발자가 먼저 `main` 브랜치에 커밋을 push했으며, 내 로컬 브랜치는 뒤처진 상태
- **오류 원인**: Git은 기본적으로 fast-forward만 허용 → 내 브랜치의 커밋이 리모트에 없는 상태로 push 시도함
- **해결 방법**:
  ```bash
  git pull --rebase origin main
  git push origin main
  ```
- **해결 방법에 대한 주의사항**:  
  - `git pull`만 사용할 경우 merge 커밋이 생겨 히스토리 복잡
  - `--rebase`는 히스토리를 정리하지만 충돌 가능성 있음
- **향후 대응 팁**: 항상 push 전 `git pull --rebase` 습관화

---

### 🔧 fatal: not a git repository

- **발생 위치**: 로컬 터미널
- **오류 메시지**:
  ```
  fatal: not a git repository (or any of the parent directories): .git
  ```
- **상황 설명**: git 리포지토리가 아닌 폴더에서 git 명령 실행
- **오류 원인**: `.git` 디렉토리 없음
- **해결 방법**:
  ```bash
  git init
  git remote add origin <repo-url>
  ```
- **해결 방법에 대한 주의사항**: 기존 리포에서 `.git` 폴더가 삭제되었다면 클론 권장
- **향후 대응 팁**: `git status` 또는 `.git` 폴더 존재 여부 확인

---

### 🔧 unstaged changes during rebase

- **오류 메시지**:
  ```
  You have unstaged changes.
  Please commit or stash them.
  ```
- **상황 설명**: 로컬 변경사항이 커밋되지 않은 상태에서 rebase 수행
- **오류 원인**: Git은 rebase 중 임시 상태이므로 깨끗한 작업 공간 필요
- **해결 방법**:
  ```bash
  git stash
  git pull --rebase origin develop
  git stash pop
  ```
- **해결 방법에 대한 주의사항**: `stash pop` 후 충돌 가능 → 충돌 시 수동 해결
- **향후 대응 팁**: 작업 전 항상 커밋하거나 stash 처리

---

### 🔧 .DS_Store 커밋됨

- **상황 설명**: macOS가 자동 생성한 숨김 파일이 Git에 포함됨
- **오류 원인**: `.gitignore`에 `.DS_Store`가 누락됨
- **해결 방법**:
  ```bash
  echo ".DS_Store" >> .gitignore
  git rm --cached .DS_Store
  git commit -m "chore: remove .DS_Store"
  ```
- **해결 방법에 대한 주의사항**: `rm --cached` 안 하면 Git 추적 유지됨
- **향후 대응 팁**: 팀 공통 `.gitignore` 설정 유지
