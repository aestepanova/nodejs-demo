<template>
  <div id="app">
    <header class="app-header">
      <h1>Vue.js Demo Productivity App</h1>
    </header>
    
    <main class="main-content">
      <ProductivityTable />
    </main>
    
    <footer class="app-footer">
      <p>&copy; 2025 Vue.js Demo Productivity App</p>
    </footer>
  </div>
</template>

<script setup>
import ProductivityTable from './ProductivityTable.vue'
</script>

<style scoped>
#app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.app-header {
  text-align: center;
  padding: 20px;
  color: white;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.app-header h1 {
  margin: 0;
  font-size: 32px;
  font-weight: 700;
}

.main-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.app-footer {
  text-align: center;
  padding: 20px;
  color: white;
  opacity: 0.8;
  margin-top: 40px;
}

.app-footer p {
  margin: 0;
  font-size: 14px;
}

/* Global styles for body */
:global(body) {
  margin: 0;
  padding: 0;
}

/* Mobile responsiveness */
@media (max-width: 768px) {
  .app-header h1 {
    font-size: 24px;
  }
  
  .main-content {
    padding: 0 10px;
  }
}
</style>