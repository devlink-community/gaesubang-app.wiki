## ✅ 기능 설명
- 사용자가 이메일과 비밀번호를 입력하여 로그인한다.
- "비밀번호를 잊으셨나요?"를 통해 비밀번호 재설정 화면으로 이동할 수 있다.
- "회원 가입" 버튼을 통해 회원가입 화면으로 이동할 수 있다.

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