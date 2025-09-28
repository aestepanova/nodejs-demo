<template>
  <div class="daily-check">
    <div 
      v-for="(day, index) in days" 
      :key="index" 
      class="day-item"
    >
      <input 
        type="checkbox" 
        :id="`day-${index}`"
        :checked="checks[index]"
        @click="$emit('toggle-day', index)"
      />
      <label :for="`day-${index}`">{{ day }}</label>
    </div>
  </div>
</template>

<script setup>
defineProps({
  days: {
    type: Array,
    required: true,
    default: () => []
  },
  checks: {
    type: Array,
    required: true,
    default: () => []
  }
})

defineEmits(['toggle-day'])
</script>

<style scoped>
.daily-check {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.day-item {
  display: flex;
  align-items: center;
  gap: 5px;
}

.day-item input[type="checkbox"] {
  margin: 0;
}

.day-item label {
  cursor: pointer;
  font-size: 14px;
}
</style>