<template>
  <div class="practice-item">
    <div v-if="!isEditing" class="practice-display" @click="enableEditing">
      {{ practiceText }}
    </div>
    <div v-if="isEditing" class="practice-edit">
      <input 
        v-model="editingText" 
        @blur="saveEdit" 
        @keyup.enter="saveEdit" 
        @keyup.escape="cancelEdit"
        class="edit-input"
        ref="editInput"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, nextTick, defineProps, defineEmits } from 'vue'

const props = defineProps({
  practiceText: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['update-practice'])

const isEditing = ref(false)
const editingText = ref('')
const editInput = ref(null)

const enableEditing = async () => {
  isEditing.value = true
  editingText.value = props.practiceText
  await nextTick()
  editInput.value?.focus()
}

const saveEdit = () => {
  if (editingText.value.trim()) {
    emit('update-practice', editingText.value.trim())
  }
  isEditing.value = false
}

const cancelEdit = () => {
  isEditing.value = false
  editingText.value = ''
}
</script>

<style scoped>
.practice-item {
  display: flex;
  align-items: center;
}

.practice-display {
  cursor: pointer;
  padding: 4px 8px;
  border-radius: 4px;
  transition: background-color 0.2s;
}

.practice-display:hover {
  background-color: #f0f0f0;
}

.edit-input {
  border: 1px solid #ccc;
  padding: 4px 8px;
  border-radius: 4px;
  outline: none;
}

.edit-input:focus {
  border-color: #007acc;
}
</style>