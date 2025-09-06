# Vue.js 웹 프로젝트 - 처음 시작하기

이 프로젝트는 Vue.js를 처음 배우는 분들을 위한 간단한 예제입니다.

## 🚀 프로젝트 실행 방법

### 1. 의존성 설치
```bash
npm install
```

### 2. 개발 서버 실행
```bash
npm run dev
```

브라우저에서 `http://localhost:3000`으로 접속하면 프로젝트를 확인할 수 있습니다.

### 3. 프로덕션 빌드
```bash
npm run build
```

## 📁 프로젝트 구조

```
testbed-web1/
├── index.html          # 메인 HTML 파일
├── style.css           # 전역 CSS 스타일
├── package.json        # 프로젝트 설정 및 의존성
├── vite.config.js      # Vite 설정 파일
├── src/
│   ├── main.js         # Vue 앱 진입점
│   ├── App.vue         # 메인 Vue 컴포넌트
│   └── components/
│       ├── Header.vue  # 헤더 컴포넌트
│       └── Footer.vue  # 푸터 컴포넌트
└── README.md           # 프로젝트 설명서
```

## 🎯 학습 내용

이 프로젝트에서 배울 수 있는 Vue.js 개념들:

### 1. 기본 구조
- **Template**: HTML과 비슷하지만 Vue의 특별한 문법 사용
- **Script**: JavaScript 코드 (데이터, 메서드 등)
- **Style**: CSS 스타일링

### 2. 데이터 바인딩
- `{{ }}` 문법으로 데이터를 화면에 표시
- `v-model`로 양방향 데이터 바인딩

### 3. 이벤트 처리
- `@click` 등으로 이벤트 처리
- 메서드 정의 및 호출

### 4. 반복문과 조건문
- `v-for`로 리스트 렌더링
- `v-if`로 조건부 렌더링

### 5. 컴포넌트
- 재사용 가능한 Vue 컴포넌트 만들기
- 컴포넌트 간 데이터 전달

## 🛠️ 사용된 기술

- **Vue.js 3**: 최신 Vue.js 프레임워크
- **Vite**: 빠른 개발 서버 및 빌드 도구
- **CSS3**: 모던 스타일링
- **ES6+**: 최신 JavaScript 문법

## 📚 다음 단계

Vue.js를 더 깊이 학습하려면:

1. **Vue Router**: 페이지 라우팅
2. **Vuex/Pinia**: 상태 관리
3. **Vue CLI**: 프로젝트 생성 도구
4. **Composition API**: Vue 3의 새로운 API

## 🤝 도움이 필요하다면

- [Vue.js 공식 문서](https://vuejs.org/)
- [Vue.js 한국어 가이드](https://kr.vuejs.org/)
- [Vite 공식 문서](https://vitejs.dev/)

---

**즐거운 Vue.js 학습 되세요! 🎉**
