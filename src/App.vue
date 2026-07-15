<template>
  <div class="localhub-app">
    <header class="navbar">
      <div class="logo">📍 LocalHub <span class="sub-logo">Busan</span></div>
      <nav class="menu-links">
        <a href="#" class="nav-item active">홈</a>
        <a href="#" class="nav-item">부산 게시판</a>
        <a href="#" class="nav-item">지도</a>
        <a href="#" class="nav-item">대시보드</a>
        <a href="#" class="nav-item">축제 캘린더</a>
        <a href="#" class="nav-item">북마크</a>
      </nav>
    </header>

    <section class="hero-banner">
      <div class="hero-content">
        <h2>오이소, 보이소, 사이소!</h2>
        <p>부산의 생생한 공공데이터와 지역 주민들의 이야기가 모이는 공간</p>
        <button class="btn-primary">시작하기</button>
      </div>
    </section>

    <main class="main-content">
      <h3 class="section-title">주요 서비스 미리보기</h3>
      
      <div class="widget-grid">
        <div class="card">
          <div class="card-icon">✍️</div>
          <h4>부산 게시판</h4>
          <p>지역 주민들과 방문객이 함께 나누는 실시간 소통 공간입니다. (CRUD 대기 중)</p>
        </div>

        <div class="card">
          <div class="card-icon">🗺️</div>
          <h4>지역 인프라 지도</h4>
          <p>음식점, 숙박, 문화시설 등 부산의 7대 관광 카테고리 데이터를 지도로 확인하세요.</p>
        </div>

        <div class="card">
          <div class="card-icon">📊</div>
          <h4>관광 & 커뮤니티 통계</h4>
          <p>부산 관광 공공데이터와 커뮤니티 활성화 현황을 차트와 표로 한눈에 볼 수 있습니다.</p>
        </div>

        <div class="card">
          <div class="card-icon">📅</div>
          <h4>축제·공연 캘린더</h4>
          <p>정보 갱신일 기준 최신화된 부산 권역의 축제 및 행사 스케줄을 제공합니다.</p>
        </div>
      </div>
    </main>

    <footer class="footer">
      <p>© 2026 LocalHub. All rights reserved. | 부산 공공데이터 기반 지역정보 커뮤니티 SPA</p>
    </footer>
  </div>
</template>

<style scoped>
/* 기본 테마 및 레이아웃 정의 */
.localhub-app {
  font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
  color: #333;
  background-color: #f8fafc;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* 상단 네비게이션 */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background-color: #ffffff;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
}
.logo {
  font-size: 1.5rem;
  font-weight: 800;
  color: #1e3a8a;
}
.sub-logo {
  font-size: 0.9rem;
  color: #3b82f6;
  font-weight: 500;
}
.menu-links .nav-item {
  text-decoration: none;
  color: #4b5563;
  margin-left: 1.5rem;
  font-weight: 600;
  transition: color 0.2s;
}
.menu-links .nav-item.active {
  color: #3b82f6;
}

/* 메인 비주얼 배너 */
.hero-banner {
  background: linear-gradient(135deg, #1e3a8a 0%, #3b82f6 100%);
  color: #ffffff;
  padding: 5rem 2rem;
  text-align: center;
}
.hero-content h2 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  font-weight: 700;
}
.hero-content p {
  font-size: 1.2rem;
  margin-bottom: 2rem;
  opacity: 0.9;
}
.btn-primary {
  background-color: #ffffff;
  color: #1e3a8a;
  border: none;
  padding: 0.75rem 2rem;
  font-size: 1rem;
  font-weight: 700;
  border-radius: 30px;
  cursor: pointer;
}

/* 본문 영역 및 그리드 */
.main-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 3rem 2rem;
  flex: 1;
}
.section-title {
  font-size: 1.75rem;
  font-weight: 700;
  text-align: center;
  margin-bottom: 2.5rem;
}
.widget-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}
.card {
  background: #ffffff;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05);
  border: 1px solid #e2e8f0;
  text-align: center;
}
.card-icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}
.card h4 {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  color: #1e293b;
}
.card p {
  color: #64748b;
  font-size: 0.95rem;
  line-height: 1.5;
}

/* 푸터 */
.footer {
  background-color: #0f172a;
  color: #94a3b8;
  text-align: center;
  padding: 1.5rem;
  font-size: 0.85rem;
  margin-top: auto;
}
</style>