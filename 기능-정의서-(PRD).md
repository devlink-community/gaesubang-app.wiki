# ℹ️ 개요

본 디렉터리는 **개수방 앱**의 각 화면 및 기능별 상세 명세서를 관리합니다.  

기능 정의서는 PRD는 "Product Requirements Document"의 약자로, 제품을 개발하거나 개선하기 위해 필요한 요구사항을 정리한 문서입니다. 제품 개발 전반에 걸쳐 중요한 역할을 하며, 주로 PM(Product Manager)이 작성합니다. PRD는 제품의 목적, 기능, 특징, 동작 등을 명확하게 정의하여 개발팀과 디자인팀 간의 커뮤니케이션을 돕고, 제품의 품질을 높이는 데 도움을 줍니다. 

각 문서는 화면 또는 기능 단위로 구성되어 있으며, 플러터 구현을 고려한 구조로 작성되었습니다.

---

## 📋 문서 작성 규칙

- 각 화면(또는 기능) 단위로 별도 파일로 작성합니다.
- 고정된 목차 포맷을 사용합니다:
  - 기능 설명
  - 입력값
  - 처리 흐름
  - 실패/예외 처리
  - 화면 이동
  - Flutter 구현 요소
- 파일명은 화면명 또는 기능명을 기준으로 snake_case를 사용합니다.
- 기능 정의서 내용 기반 다이어그램 작성

---


# 📄 1. SignIn 화면
<details>
<summary>
## ✅ 기능 설명</summary>
- 사용자가 이메일과 비밀번호를 입력하여 로그인한다.
- "비밀번호를 잊으셨나요?"를 통해 비밀번호 재설정 화면으로 이동할 수 있다.
- "회원 가입" 버튼을 통해 회원가입 화면으로 이동할 수 있다.
</details>

## 🛠️ 입력값
- Email (String)
- Password (String)

## 🔄 처리 흐름
- 이메일, 비밀번호 입력
- "로그인" 버튼 클릭
- 입력값 유효성 검사
- 로그인 API 호출
- 성공 시 세션 저장 및 홈 이동
- 실패 시 에러 메시지 표시

## ❌ 실패/예외 처리
- 이메일/비밀번호 미입력 ➔ "이메일과 비밀번호를 입력해주세요" 경고
- 인증 실패 ➔ "로그인 정보가 일치하지 않습니다"
- 서버 오류 ➔ "서버 오류가 발생했습니다"

## 🔀 화면 이동
- 로그인 성공 ➔ HomeScreen 이동
- "비밀번호를 잊으셨나요?" 클릭 ➔ ForgetPasswordScreen 이동
- "회원가입" 클릭 ➔ SignUpScreen 이동

## 🧩 Flutter 구현 요소
- `TextField` (이메일 입력)
- `TextField` (비밀번호 입력)
- `ElevatedButton` (로그인 버튼)
- `TextButton` ("비밀번호를 잊으셨나요?")
- `TextButton` ("회원가입")
- `LoginViewModel` (AsyncNotifier 사용)

```mermaid
graph TD

%% 화면 UI
SignInScreen["SignInScreen (이메일, 비밀번호 입력)"]
SignInScreenRoot["SignInScreenRoot (상태 관리)"]

%% 이벤트 연결
SignInScreen -->|"로그인 버튼 클릭"| SignInScreenRoot
SignInScreenRoot -->|"로그인 요청"| SignInUseCase

%% UseCase 호출 및 결과 처리
SignInUseCase["SignInUseCase (로그인 처리)"] --> AuthRepositoryImpl["AuthRepositoryImpl"]
AuthRepositoryImpl -->|"로그인 결과"| SignInNotifier["SignInNotifier (상태 업데이트)"]

%% 상태에 따른 화면 흐름
SignInNotifier -->|"성공: 홈 화면 이동"| HomeScreen["HomeScreen"]
SignInNotifier -->|"실패: 에러 메시지 표시"| ErrorMessage["로그인 실패 메시지"]

```

---

# 📄 2. SignUp 화면

## ✅ 기능 설명
- 사용자가 닉네임, 이메일, 비밀번호를 입력하고 비밀번호를 재입력하여 확인한다.
- 약관에 동의해야 회원가입을 완료할 수 있다.

## 🛠️ 입력값
- Nickname (String)
- Email (String)
- Password (String)
- ConfirmPassword (String)
- TermsAgreement (bool)

## 🔄 처리 흐름
- 닉네임, 이메일, 비밀번호, 비밀번호 확인 입력
- 약관 동의 체크
- "회원가입" 버튼 클릭
- 입력값 유효성 검사
- 이메일 중복 체크
- 비밀번호 일치 여부 확인
- 약관 동의 여부 확인
- 회원가입 API 호출
- 성공 시 자동 로그인 처리

## ❌ 실패/예외 처리
- 필수 입력값 누락 ➔ "모든 필드를 입력해주세요"
- 이메일 형식 오류 ➔ "이메일 형식을 확인해주세요"
- 비밀번호 불일치 ➔ "비밀번호가 일치하지 않습니다"
- 약관 미동의 ➔ "약관에 동의해야 합니다"
- 이메일 중복 ➔ "이미 사용 중인 이메일입니다"
- 서버 오류 ➔ "서버 오류가 발생했습니다"

## 🔀 화면 이동
- 회원가입 성공 ➔ HomeScreen 이동
- 실패 시 ➔ 현재 화면 유지 + 에러 메시지 표시
- 약관 체크박스 클릭 ➔ TermsScreen 이동

## 🧩 Flutter 구현 요소
- `TextField` (닉네임, 이메일, 비밀번호, 비밀번호 확인)
- `Checkbox` (약관 동의)
- `ElevatedButton` (회원가입 버튼)
- `TextButton` (약관 상세 보기)
- `SignUpViewModel` (AsyncNotifier 사용)

```mermaid
graph TD

%% 화면 UI
SignUpScreen["SignUpScreen (닉네임, 이메일, 비밀번호, 비밀번호 확인, 약관 동의)"]
SignUpScreenRoot["SignUpScreenRoot (상태 관리)"]

%% 이벤트 연결
SignUpScreen -->|"회원가입 버튼 클릭"| SignUpScreenRoot
SignUpScreenRoot -->|"회원가입 요청"| SignUpUseCase

%% UseCase 호출 및 결과 처리
SignUpUseCase["SignUpUseCase (회원가입 처리)"] --> AuthRepositoryImpl["AuthRepositoryImpl"]
AuthRepositoryImpl -->|"회원가입 결과"| SignUpNotifier["SignUpNotifier (상태 업데이트)"]

%% 상태에 따른 화면 흐름
SignUpNotifier -->|"성공: 홈 화면 이동"| HomeScreen["HomeScreen"]
SignUpNotifier -->|"실패: 에러 메시지 표시"| ErrorMessage["회원가입 실패 메시지"]

```

---

# 📄 3. 약관(Terms) 화면

## ✅ 기능 설명
- 사용자가 회원가입 과정 중 약관 내용을 열람하고 동의 여부를 결정할 수 있다.

## 🛠️ 입력값
- 없음 (단순 열람)

## 🔄 처리 흐름
- 회원가입 화면에서 약관 상세 보기 링크 클릭
- TermsScreen으로 이동
- 약관 내용 표시
- 사용자가 약관 내용 확인 후 동의 체크

## ❌ 실패/예외 처리
- 약관 미동의 상태에서 회원가입 시 ➔ "약관에 동의해야 합니다" 에러 표시

## 🔀 화면 이동
- 약관 확인 완료 ➔ SignUpScreen으로 복귀
- 복귀 시 약관 체크박스 상태 갱신

## 🧩 Flutter 구현 요소
- `SingleChildScrollView` (약관 내용 표시)
- `Checkbox` (약관 동의 확인)
- `ElevatedButton` (돌아가기/확인 버튼)
```mermaid
graph TD

%% 화면 UI
TermsScreen["TermsScreen (약관 내용 표시)"]
TermsScreenRoot["TermsScreenRoot (약관 동의 상태 관리)"]

%% 이벤트 연결
TermsScreen -->|"동의 체크 후 돌아가기"| TermsScreenRoot
TermsScreenRoot -->|"약관 동의 상태 업데이트"| SignUpScreenRoot

```
---

# 📄 4. Forget Password 화면

## ✅ 기능 설명
- 사용자가 이메일을 입력하여 비밀번호 재설정 메일을 발송 요청한다.

## 🛠️ 입력값
- Email (String)

## 🔄 처리 흐름
- 이메일 입력
- "비밀번호 재설정 메일 보내기" 버튼 클릭
- 이메일 형식 유효성 검사
- 재설정 메일 발송 API 호출
- 성공 시 안내 메시지 표시
- 실패 시 오류 메시지 표시

## ❌ 실패/예외 처리
- 이메일 입력 안 함 ➔ "이메일을 입력해주세요"
- 이메일 형식 오류 ➔ "이메일 형식이 올바르지 않습니다"
- 등록된 이메일 없음 ➔ "등록된 이메일을 찾을 수 없습니다"
- 서버 오류 ➔ "서버 오류가 발생했습니다"

## 🔀 화면 이동
- 재설정 메일 발송 성공 ➔ SignInScreen으로 복귀
- 실패 ➔ 현재 화면 유지

## 🧩 Flutter 구현 요소
- `TextField` (이메일 입력)
- `ElevatedButton` (비밀번호 재설정 메일 발송)
- `ForgetPasswordViewModel` (AsyncNotifier 사용)
- 안내 Dialog 표시


## 🖥️ 다이어그램
```mermaid
graph TD

%% 화면 UI
ForgetPasswordScreen["ForgetPasswordScreen (이메일 입력)"]
ForgetPasswordScreenRoot["ForgetPasswordScreenRoot (상태 관리)"]

%% 이벤트 연결
ForgetPasswordScreen -->|"비밀번호 재설정 버튼 클릭"| ForgetPasswordScreenRoot
ForgetPasswordScreenRoot -->|"재설정 메일 요청"| ForgetPasswordUseCase

%% UseCase 호출 및 결과 처리
ForgetPasswordUseCase["ForgetPasswordUseCase (이메일 검증 및 재설정 메일 발송)"] --> AuthRepositoryImpl["AuthRepositoryImpl"]
AuthRepositoryImpl -->|"메일 발송 결과"| ForgetPasswordNotifier["ForgetPasswordNotifier (상태 업데이트)"]

%% 상태에 따른 화면 흐름
ForgetPasswordNotifier -->|"성공: 메일 발송 안내"| SuccessMessage["비밀번호 재설정 메일 발송"]
ForgetPasswordNotifier -->|"실패: 에러 메시지 표시"| ErrorMessage["이메일 오류 메시지"]
```