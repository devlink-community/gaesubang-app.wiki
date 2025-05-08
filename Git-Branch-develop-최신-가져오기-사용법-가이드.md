`git pull --rebase origin develop` 명령어는 **로컬 브랜치에서 최신 develop 브랜치 내용을 가져오되, rebase 방식으로 적용**하는 명령입니다. 주로 *기존 커밋을 깔끔하게 유지하며 최신 develop을 따라가고 싶을 때* 사용됩니다.

---

## ✅ 사용 목적

* `develop` 브랜치에 누군가 푸시한 최신 커밋들을 **현재 로컬 브랜치에 합치되, merge 커밋 없이 깔끔하게** 적용함.
* 협업 시 커밋 히스토리를 **더 깔끔하게 유지**하려는 경우 자주 사용됨.

---

## 🛠️ 사용법 가이드

### 1. **전제 조건**

* 현재 브랜치는 `feature/xyz` 같은 develop에서 분기한 브랜치라고 가정

```bash
git checkout feature/xyz  # 작업 중인 브랜치
```

---

### 2. **최신 develop 내용을 내 브랜치에 반영**

```bash
git pull --rebase origin develop
```

### 실행 결과:

* `origin/develop`에서 최신 내용을 받아와
* 내 브랜치에 **rebase** 방식으로 적용 (`내 커밋들을 다시 적용함`)

---

## 🔁 작동 방식 (예시)

```
A---B---C (origin/develop)
         \
          D---E (feature/xyz)  ← 현재 브랜치
```

`git pull --rebase origin develop` 실행 시:

```
A---B---C---D'---E' (feature/xyz)  ← D와 E 커밋이 최신 develop 뒤로 재배치됨
```

---

## 🧹 주의 사항

* 충돌 발생 시 수동으로 해결하고 `git rebase --continue` 입력
* 이미 push한 브랜치에서 rebase 한 경우엔 **강제 push 필요**:

  ```bash
  git push --force-with-lease
  ```

---

## 💡 팁: 자주 쓴다면 alias로 등록

```bash
git config --global alias.rbdev "pull --rebase origin develop"
# 사용 시: git rbdev
```

---

원하는 게 매번 develop 최신화라면 이 방식은 잘 맞습니다. 충돌 해결까지 포함한 플로우도 도와드릴까요?
