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

## 📚 기능 명세서 목록
 
### ℹ️ 개요
- 기능 명세서는 [devlink-docs](https://github.com/devlink-community/devlink-docs/blob/main/README.md) 레포지토리로 관리하고 있습니다.
- 각 역할 담당자가 수정 사항이 있을 경우 수정 가능합니다.



### 🔐 인증
- [인증 기능 명세](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/auth_feature_spec.md)

### 🏠 메인
- [홈 화면](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/home_screen_spec.md)

### 💬 커뮤니티
- [커뮤니티 글 목록](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/community_list_screen_spec.md)
- [커뮤니티 글 검색](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/community_list_search_screen_spec.md)
- [커뮤니티 글 상세 보기](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/community_detail_screen_spec.md)
- [커뮤니티 글 작성](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/community_write_screen_spec.md)

### 👥 그룹
- [그룹 생성](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/create_group_screen_spec.md)
- [그룹 목록 조회](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/group_list_screen_spec.md)
- [그룹 검색](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/group_search_screen_spec.md)
- [그룹 상세 보기](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/group_detail_screen_spec.md)
- [그룹 집중 타이머](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/group_timer_screen_spec.md)
- [그룹 출석부](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/group_attendance_screen_spec.md)
- [그룹 설정 수정/탈퇴](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/group_setting_screen_spec.md)

### 👤 프로필
- [프로필 조회](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/profile_screen_spec.md)
- [프로필 수정](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/edit_profile_screen_spec.md)
- [설정(로그아웃/회원탈퇴 등)](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/settings_screen_spec.md)

### 🗺️ 위치
- [위치 기반 지도 탐색](https://github.com/devlink-community/devlink-docs/blob/main/feature_spec/map_screen_spec.md)

## ✨ 참고

- 본 문서는 플러터 프로젝트 구조에 맞춰 실제 구현을 고려하여 작성되었습니다.
- 문서 내용은 향후 추가 기능, 화면 개편 등에 따라 업데이트될 수 있습니다.

