<!-- _Sidebar.md -->
<div class="sidebar-container">
  <div class="sidebar-header">
    <img src="https://github.com/devlink-community/gaesubang-app/raw/main/assets/icon/icon.png" alt="개수방 앱 로고" onerror="this.src='https://github.githubassets.com/assets/GitHub-Mark-ea2971cee799.png'; this.style.width='40px';" width="70px">
    <h1>개수방 앱 문서</h1>
  </div>

  <div class="sidebar-nav">
    <div class="nav-item">
      <a href="Home" class="nav-link">🏠 홈</a>
    </div>

    <div class="nav-item">
      <a href="Git-Branch-%EC%A0%84%EB%9E%B5" class="nav-link">🌿 Git Branch 전략</a>
    </div>

    <div class="nav-section">
      <div class="section-header" onclick="toggleSection('prd')">
        <span class="toggle-icon">▶</span>
        <span class="section-title">📝 기능 정의서 (PRD)</span>
      </div>
      <div id="prd" class="section-content">
        <div class="nav-item sub-item">
          <a href="%EA%B8%B0%EB%8A%A5-%EC%A0%95%EC%9D%98%EC%84%9C-(PRD)" class="nav-link">개요</a>
        </div>
        <div class="nav-section sub-section">
          <div class="section-header" onclick="toggleSection('auth')">
            <span class="toggle-icon">▶</span>
            <span class="section-title">인증</span>
          </div>
          <div id="auth" class="section-content">
            <div class="nav-item sub-sub-item">
              <a href="PRD-로그인" class="nav-link">로그인</a>
            </div>
            <div class="nav-item sub-sub-item">
              <a href="PRD-회원가입" class="nav-link">회원가입</a>
            </div>
            <div class="nav-item sub-sub-item">
              <a href="PRD-비밀번호-찾기" class="nav-link">비밀번호 찾기</a>
            </div>
          </div>
        </div>
        <div class="nav-section sub-section">
          <div class="section-header" onclick="toggleSection('main')">
            <span class="toggle-icon">▶</span>
            <span class="section-title">메인 기능</span>
          </div>
          <div id="main" class="section-content">
            <div class="nav-item sub-sub-item">
              <a href="PRD-홈화면" class="nav-link">홈화면</a>
            </div>
            <div class="nav-item sub-sub-item">
              <a href="PRD-개수방-목록" class="nav-link">개수방 목록</a>
            </div>
            <div class="nav-item sub-sub-item">
              <a href="PRD-개수방-상세" class="nav-link">개수방 상세</a>
            </div>
            <div class="nav-item sub-sub-item">
              <a href="PRD-개수방-생성" class="nav-link">개수방 생성</a>
            </div>
          </div>
        </div>
        <div class="nav-section sub-section">
          <div class="section-header" onclick="toggleSection('chat')">
            <span class="toggle-icon">▶</span>
            <span class="section-title">채팅</span>
          </div>
          <div id="chat" class="section-content">
            <div class="nav-item sub-sub-item">
              <a href="PRD-채팅방" class="nav-link">채팅방</a>
            </div>
            <div class="nav-item sub-sub-item">
              <a href="PRD-메시지-전송" class="nav-link">메시지 전송</a>
            </div>
            <div class="nav-item sub-sub-item">
              <a href="PRD-파일-공유" class="nav-link">파일 공유</a>
            </div>
          </div>
        </div>
        <div class="nav-section sub-section">
          <div class="section-header" onclick="toggleSection('profile')">
            <span class="toggle-icon">▶</span>
            <span class="section-title">프로필</span>
          </div>
          <div id="profile" class="section-content">
            <div class="nav-item sub-sub-item">
              <a href="PRD-내-프로필" class="nav-link">내 프로필</a>
            </div>
            <div class="nav-item sub-sub-item">
              <a href="PRD-프로필-수정" class="nav-link">프로필 수정</a>
            </div>
          </div>
        </div>
        <div class="nav-section sub-section">
          <div class="section-header" onclick="toggleSection('settings')">
            <span class="toggle-icon">▶</span>
            <span class="section-title">설정</span>
          </div>
          <div id="settings" class="section-content">
            <div class="nav-item sub-sub-item">
              <a href="PRD-앱-설정" class="nav-link">앱 설정</a>
            </div>
            <div class="nav-item sub-sub-item">
              <a href="PRD-알림-설정" class="nav-link">알림 설정</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<style>
.sidebar-container {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
  padding: 10px;
  background-color: #f8f9fa;
  border-radius: 8px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.05);
}

.sidebar-header {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-bottom: 15px;
  margin-bottom: 15px;
  border-bottom: 1px solid #e1e4e8;
  text-align: center;
}

.sidebar-header h1 {
  font-size: 1.5rem;
  margin-top: 10px;
  color: #24292e;
}

.nav-item {
  margin: 4px 0;
}

.nav-link {
  display: block;
  padding: 6px 10px;
  text-decoration: none;
  color: #0366d6;
  border-radius: 4px;
  transition: background-color 0.2s;
}

.nav-link:hover {
  background-color: #e1e4e8;
  text-decoration: none;
}

.section-header {
  padding: 8px 10px;
  margin: 5px 0;
  background-color: #e1e4e8;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  font-weight: 600;
  color: #24292e;
  transition: background-color 0.2s;
}

.section-header:hover {
  background-color: #d1d5d8;
}

.toggle-icon {
  display: inline-block;
  margin-right: 10px;
  transition: transform 0.3s;
  font-size: 10px;
}

.toggle-icon.expanded {
  transform: rotate(90deg);
}

.section-title {
  flex: 1;
}

.section-content {
  display: none;
  padding-left: 15px;
  margin-top: 5px;
  margin-bottom: 5px;
}

.sub-item {
  padding-left: 15px;
}

.sub-section .section-header {
  padding: 6px 10px;
  background-color: #f0f0f0;
  font-weight: 500;
  font-size: 0.95em;
}

.sub-sub-item {
  padding-left: 10px;
}
</style>

<script>
function toggleSection(id) {
  const section = document.getElementById(id);
  const header = section.previousElementSibling;
  const icon = header.querySelector('.toggle-icon');
  
  if (section.style.display === 'block') {
    section.style.display = 'none';
    icon.classList.remove('expanded');
  } else {
    section.style.display = 'block';
    icon.classList.add('expanded');
  }
}

// 페이지 로드 후 현재 페이지와 일치하는 메뉴 항목 강조
document.addEventListener('DOMContentLoaded', function() {
  const currentPath = window.location.pathname;
  const links = document.querySelectorAll('.nav-link');
  
  links.forEach(link => {
    if (currentPath.includes(link.getAttribute('href'))) {
      link.style.backgroundColor = '#e1e4e8';
      link.style.fontWeight = 'bold';
      
      // 해당 섹션 펼치기
      let parent = link.closest('.section-content');
      while (parent) {
        parent.style.display = 'block';
        const header = parent.previousElementSibling;
        if (header && header.classList.contains('section-header')) {
          header.querySelector('.toggle-icon').classList.add('expanded');
        }
        parent = parent.parentElement.closest('.section-content');
      }
    }
  });
});
</script>