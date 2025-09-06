<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-content">
        <div class="footer-section">
          <h3>Vue.js 학습 프로젝트</h3>
          <p>처음 시작하는 웹 개발자를 위한 Vue.js 예제입니다.</p>
        </div>
        <div class="footer-section">
          <h3>학습 내용</h3>
          <ul>
            <li>Vue.js 기본 문법</li>
            <li>컴포넌트 구조</li>
            <li>이벤트 처리</li>
            <li>데이터 바인딩</li>
          </ul>
        </div>
        <div class="footer-section">
          <h3>연락처</h3>
          <p>📧 이메일: example@email.com</p>
          <p>🌐 웹사이트: www.example.com</p>
        </div>
      </div>
      <div class="footer-bottom">
        <p>&copy; 2024 Vue.js 학습 프로젝트. 모든 권리 보유.</p>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'Footer'
}
</script>

<style scoped>
.footer {
  background-color: #2c3e50;
  color: white;
  padding: 2rem 0 1rem;
  margin-top: auto;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin-bottom: 2rem;
}

.footer-section h3 {
  color: #3498db;
  margin-bottom: 1rem;
}

.footer-section ul {
  list-style: none;
  padding: 0;
}

.footer-section li {
  margin-bottom: 0.5rem;
}

.footer-bottom {
  border-top: 1px solid #34495e;
  padding-top: 1rem;
  text-align: center;
  color: #bdc3c7;
}

@media (max-width: 768px) {
  .footer-content {
    grid-template-columns: 1fr;
    gap: 1rem;
  }
}
</style>
