<template>
  <!-- Vue.js의 템플릿 부분 - HTML과 비슷하지만 Vue의 특별한 문법 사용 -->
  <div class="app">
    <!-- 헤더 컴포넌트 -->
    <Header />
    
    <!-- 메인 콘텐츠 -->
    <main class="main-content">
      <div class="container">
        <h1>{{ title }}</h1>
        <p class="welcome-message">{{ welcomeMessage }}</p>
        
        <!-- 카운터 예제 -->
        <div class="counter-section">
          <h2>간단한 카운터 예제</h2>
          <p>현재 카운트: <span class="count">{{ count }}</span></p>
          <div class="buttons">
            <button @click="increment" class="btn btn-primary">증가</button>
            <button @click="decrement" class="btn btn-secondary">감소</button>
            <button @click="reset" class="btn btn-danger">리셋</button>
          </div>
        </div>
        
        <!-- 할 일 목록 예제 -->
        <div class="todo-section">
          <h2>할 일 목록</h2>
          <div class="todo-input">
            <input 
              v-model="newTodo" 
              @keyup.enter="addTodo"
              placeholder="새로운 할 일을 입력하세요..."
              class="todo-input-field"
            >
            <button @click="addTodo" class="btn btn-primary">추가</button>
          </div>
          <ul class="todo-list">
            <li v-for="(todo, index) in todos" :key="index" class="todo-item">
              <span :class="{ completed: todo.completed }">{{ todo.text }}</span>
              <div class="todo-actions">
                <button @click="toggleTodo(index)" class="btn btn-small">
                  {{ todo.completed ? '완료 취소' : '완료' }}
                </button>
                <button @click="removeTodo(index)" class="btn btn-small btn-danger">삭제</button>
              </div>
            </li>
          </ul>
        </div>
      </div>
    </main>
    
    <!-- 푸터 컴포넌트 -->
    <Footer />
  </div>
</template>

<script>
// Vue.js의 스크립트 부분 - JavaScript 코드
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'

export default {
  name: 'App',
  components: {
    Header,
    Footer
  },
  data() {
    // 컴포넌트의 데이터 (상태)
    return {
      title: 'Vue.js 웹 프로젝트에 오신 것을 환영합니다! 🎉',
      welcomeMessage: '이것은 Vue.js를 처음 배우는 분들을 위한 간단한 예제입니다.',
      count: 0,
      newTodo: '',
      todos: [
        { text: 'Vue.js 기본 문법 배우기', completed: false },
        { text: '컴포넌트 만들기', completed: false },
        { text: '이벤트 처리하기', completed: false }
      ]
    }
  },
  methods: {
    // 컴포넌트의 메서드들 (함수들)
    increment() {
      this.count++
    },
    decrement() {
      this.count--
    },
    reset() {
      this.count = 0
    },
    addTodo() {
      if (this.newTodo.trim()) {
        this.todos.push({
          text: this.newTodo.trim(),
          completed: false
        })
        this.newTodo = ''
      }
    },
    toggleTodo(index) {
      this.todos[index].completed = !this.todos[index].completed
    },
    removeTodo(index) {
      this.todos.splice(index, 1)
    }
  }
}
</script>

<style scoped>
/* Vue.js의 스타일 부분 - CSS */
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.main-content {
  flex: 1;
  padding: 2rem 0;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 0 1rem;
}

h1 {
  color: #2c3e50;
  text-align: center;
  margin-bottom: 1rem;
}

.welcome-message {
  text-align: center;
  color: #7f8c8d;
  font-size: 1.1rem;
  margin-bottom: 2rem;
}

.counter-section, .todo-section {
  background: #f8f9fa;
  padding: 1.5rem;
  border-radius: 8px;
  margin-bottom: 2rem;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.counter-section h2, .todo-section h2 {
  color: #34495e;
  margin-bottom: 1rem;
}

.count {
  font-size: 1.5rem;
  font-weight: bold;
  color: #e74c3c;
}

.buttons {
  display: flex;
  gap: 0.5rem;
  margin-top: 1rem;
}

.btn {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  transition: background-color 0.3s;
}

.btn-primary {
  background-color: #3498db;
  color: white;
}

.btn-primary:hover {
  background-color: #2980b9;
}

.btn-secondary {
  background-color: #95a5a6;
  color: white;
}

.btn-secondary:hover {
  background-color: #7f8c8d;
}

.btn-danger {
  background-color: #e74c3c;
  color: white;
}

.btn-danger:hover {
  background-color: #c0392b;
}

.btn-small {
  padding: 0.25rem 0.5rem;
  font-size: 0.8rem;
}

.todo-input {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.todo-input-field {
  flex: 1;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
}

.todo-list {
  list-style: none;
  padding: 0;
}

.todo-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem;
  border-bottom: 1px solid #eee;
}

.todo-item:last-child {
  border-bottom: none;
}

.completed {
  text-decoration: line-through;
  color: #7f8c8d;
}

.todo-actions {
  display: flex;
  gap: 0.5rem;
}
</style>
