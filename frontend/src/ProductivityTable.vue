<template>
  <h1>Productivity Table</h1>
  <table>
    <thead>
      <tr>
        <th v-for="header in headers" :key="header">{{ header }}</th>
      </tr>
    </thead>
    <tbody>
      <PracticeRow
        v-for="(row, rowIdx) in rows"
        :key="rowIdx"
        :row="row"
        :days="days"
        @toggle-day="dayIdx => togglePracticeDay(rowIdx, dayIdx)"
        @edit-practice="newName => rows[idx].name = newName"
      />
    </tbody>
  </table>
</template>

<script setup>
import PracticeRow from './PracticeRow.vue'

const headers = ['Практика', 'Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс']
const rows = [ { name: 'Зарядка', checks: [false, false, false, false, false, false, false] },
              { name: 'Проверка почты', checks: [false, false, false, false, false, false, false] },]
const days = ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс']

function togglePracticeDay(rowIdx, dayIdx) {
  rows[rowIdx].checks[dayIdx] != rows[rowIdx].checks[dayIdx]
}
</script>


<style scoped>
.productivity-table-container {
  max-width: 800px;
  margin: 20px auto;
  padding: 0;
  background: transparent;
}

table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

thead {
  background: #f8f9fa;
  border-bottom: 2px solid #e9ecef;
}

th {
  padding: 16px 20px;
  text-align: center;
  font-weight: 600;
  font-size: 1.1em;
  color: #495057;
  border-bottom: 1px solid #dee2e6;
}

th:first-child {
  border-top-left-radius: 12px;
}

th:last-child {
  border-top-right-radius: 12px;
}

td {
  padding: 16px 20px;
  text-align: center;
  border-bottom: 1px solid #f1f3f4;
  vertical-align: middle;
}

tr:last-child td {
  border-bottom: none;
}

tr:last-child td:first-child {
  border-bottom-left-radius: 12px;
}

tr:last-child td:last-child {
  border-bottom-right-radius: 12px;
}

/* Checkbox styling */
input[type="checkbox"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
  accent-color: #007bff;
}

/* Hover effects */
tr:hover {
  background-color: #f8f9fa;
}

/* Responsive design */
@media (max-width: 768px) {
  .productivity-table-container {
    margin: 10px;
    padding: 0;
  }
  
  th, td {
    padding: 12px 16px;
    font-size: 0.9em;
  }
}
</style>