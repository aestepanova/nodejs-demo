<script setup>
const props = defineProps({ practiceText: String })
const emit = defineEmits(['edit-practice'])
const editing = ref(false)
const newName = ref(props.practiceText)

function save() {
  emit('edit-practice', newName.value)
  editing.value = false
}
</script>
<template>
  <div>
    <span v-if="!editing" @click="editing = true">
      {{ practiceText }} ✏️
    </span>
    <span v-else>
      <input v-model="newName" />
      <button @click="save">Сохранить</button>
      <button @click="editing = false">Отмена</button>
    </span>
  </div>
</template>
