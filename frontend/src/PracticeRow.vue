<script setup>
import PracticeComponent from './PracticeComponent.vue'
import DailyCheckComponent from './DailyCheckComponent.vue'

defineProps({
  row: Object,
  days: Array
})
// row - объект { name, checks }

function updatePracticeName(idx, newValue) {
  practices[idx].name = newValue
}

</script>

<template>
  <tr>
    <td>
<PracticeComponent
  :practice-text="row.name"
  @edit-practice="newName => $emit('edit-practice', newName)"
/>

    </td>
    <td v-for="day in days"
    :key="day">
<DailyCheckComponent
        :checks="row.checks"
        :days="days"
        @toggle-day="idx => $emit('toggle-day', idx)" 
      /> 
    </td>
  </tr>
</template>
