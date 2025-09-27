<template>
  <div class="productivity-table">
    <h1 class="main-title">Таблицы продуктивности</h1>
    <h2 class="subtitle">Ежедневные практики</h2>
    
    <div class="table-container">
      <table>
        <thead>
          <tr>
            <th class="practice-column">Практика</th>
            <th v-for="date in dates" :key="date" class="date-column">{{ date }}</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="practice in practices" :key="practice.id">
            <td class="practice-name">
              <span class="practice-icon">{{ practice.icon }}</span>
              {{ practice.name }}
            </td>
            <td v-for="date in dates" :key="date" class="checkbox-cell">
              <span v-if="isCompleted(practice.id, date)" class="checkmark">✓</span>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
// Статичные данные для таблицы
const dates = [
  '01.09', '02.09', '03.09', '04.09', '05.09', '06.09', '07.09',
  '08.09', '09.09', '10.09', '11.09', '12.09', '13.09', '14.09'
]

const practices = [
  { id: 1, name: 'Медитация', icon: '🧘' },
  { id: 2, name: 'Спорт', icon: '💪' },
  { id: 3, name: 'Чтение', icon: '📚' },
  { id: 4, name: 'Изучение языка', icon: '🌍' },
  { id: 5, name: 'Планирование дня', icon: '📅' },
  { id: 6, name: 'Здоровый сон', icon: '😴' },
  { id: 7, name: 'Питьевой режим', icon: '💧' },
  { id: 8, name: 'Правильное питание', icon: '🥗' }
]

// Данные о выполненных практиках (статичные)
const completedTasks = {
  '1-01.09': true, '1-02.09': true, '1-04.09': true,
  '2-01.09': true, '2-03.09': true, '2-05.09': true,
  '3-02.09': true, '3-03.09': true, '3-04.09': true, '3-06.09': true,
  '4-01.09': true, '4-05.09': true,
  '5-01.09': true, '5-02.09': true, '5-03.09': true, '5-04.09': true, '5-05.09': true,
  '6-02.09': true, '6-04.09': true, '6-06.09': true,
  '7-01.09': true, '7-02.09': true, '7-03.09': true, '7-04.09': true, '7-05.09': true, '7-06.09': true,
  '8-03.09': true, '8-05.09': true, '8-07.09': true
}

// Функция для проверки выполнения задачи
const isCompleted = (practiceId, date) => {
  return completedTasks[`${practiceId}-${date}`] || false
}
</script>

<style scoped>
.productivity-table {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.main-title {
  text-align: center;
  font-size: 2.5rem;
  color: #2c3e50;
  margin-bottom: 10px;
  font-weight: 700;
}

.subtitle {
  text-align: center;
  font-size: 1.5rem;
  color: #7f8c8d;
  margin-bottom: 30px;
  font-weight: 400;
}

.table-container {
  overflow-x: auto;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  background: white;
}

table {
  width: 100%;
  border-collapse: collapse;
  background: white;
}

th {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 15px 10px;
  text-align: center;
  font-weight: 600;
  border: 1px solid #ddd;
  position: sticky;
  top: 0;
  z-index: 10;
}

.practice-column {
  min-width: 200px;
  text-align: left;
  position: sticky;
  left: 0;
  z-index: 11;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.date-column {
  min-width: 60px;
  font-size: 0.9rem;
}

td {
  padding: 12px 10px;
  text-align: center;
  border: 1px solid #e0e0e0;
  vertical-align: middle;
}

.practice-name {
  text-align: left;
  font-weight: 500;
  background: #f8f9fa;
  position: sticky;
  left: 0;
  z-index: 5;
  border-right: 2px solid #dee2e6;
  min-width: 200px;
}

.practice-icon {
  margin-right: 8px;
  font-size: 1.2rem;
}

.checkbox-cell {
  width: 60px;
  background: #fdfdfd;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.checkbox-cell:hover {
  background-color: #f0f8ff;
}

.checkmark {
  color: #27ae60;
  font-size: 1.5rem;
  font-weight: bold;
  display: inline-block;
  animation: checkmark-appear 0.3s ease-in-out;
}

@keyframes checkmark-appear {
  from {
    opacity: 0;
    transform: scale(0.5);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

/* Полосатость для строк */
tbody tr:nth-child(even) .checkbox-cell {
  background-color: #f8f9fa;
}

tbody tr:hover td:not(.practice-name) {
  background-color: #e3f2fd;
}

/* Адаптивность */
@media (max-width: 768px) {
  .main-title {
    font-size: 2rem;
  }
  
  .subtitle {
    font-size: 1.2rem;
  }
  
  .practice-column {
    min-width: 150px;
  }
  
  .practice-name {
    min-width: 150px;
    font-size: 0.9rem;
  }
  
  .date-column {
    min-width: 50px;
    font-size: 0.8rem;
  }
  
  td {
    padding: 8px 5px;
  }
}
</style>