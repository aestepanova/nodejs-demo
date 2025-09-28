<template>
  <div class="flag-cell">
    <div class="flag-container" :class="{ 'flag-interactive': allowEdit }">
      <span class="flag-emoji" v-if="flagType">{{ flagEmoji }}</span>
      <span class="flag-text" v-if="!flagType || showText">{{ flagText }}</span>
      <div class="flag-actions" v-if="allowEdit">
        <button class="change-flag-btn" @click="changeFlag" title="Изменить флаг">🎨</button>
        <button class="remove-flag-btn" @click="removeFlag" title="Удалить флаг">❌</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, defineProps, defineEmits } from 'vue'

// Словарь флагов стран с эмодзи
const FLAGS = {
  'RU': { emoji: '🇷🇺', name: 'Россия' },
  'US': { emoji: '🇺🇸', name: 'США' },
  'DE': { emoji: '🇩🇪', name: 'Германия' },
  'FR': { emoji: '🇫🇷', name: 'Франция' },
  'GB': { emoji: '🇬🇧', name: 'Великобритания' },
  'IT': { emoji: '🇮🇹', name: 'Италия' },
  'ES': { emoji: '🇪🇸', name: 'Испания' },
  'CN': { emoji: '🇨🇳', name: 'Китай' },
  'JP': { emoji: '🇯🇵', name: 'Япония' },
  'KR': { emoji: '🇰🇷', name: 'Южная Корея' }
}

const props = defineProps({
  flagType: {
    type: String, // Код страны (RU, US, DE, etc.) или null для текстового флага
    default: null
  },
  flagText: {
    type: String,
    default: '🏳️'
  },
  showText: {
    type: Boolean,
    default: false // Показывать текст рядом с эмодзи флага
  },
  allowEdit: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['change-flag', 'remove-flag'])

const flagEmoji = computed(() => {
  if (props.flagType && FLAGS[props.flagType]) {
    return FLAGS[props.flagType].emoji
  }
  return props.flagText
})

function changeFlag() {
  // Показать список доступных флагов для выбора
  emit('change-flag', { current: props.flagType, available: FLAGS })
}

function removeFlag() {
  emit('remove-flag')
}
</script>

<style scoped>
.flag-cell {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 4px;
}

.flag-container {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 4px 8px;
  border-radius: 4px;
  transition: all 0.2s ease;
  position: relative;
}

.flag-interactive {
  cursor: pointer;
}

.flag-interactive:hover {
  background-color: #f0f8ff;
  transform: scale(1.05);
}

.flag-emoji {
  font-size: 20px;
  line-height: 1;
}

.flag-text {
  font-size: 14px;
  font-weight: 500;
  color: #333;
}

.flag-actions {
  display: none;
  position: absolute;
  right: -60px;
  top: 50%;
  transform: translateY(-50%);
  gap: 2px;
  background: white;
  padding: 2px;
  border-radius: 4px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.15);
}

.flag-interactive:hover .flag-actions {
  display: flex;
}

.change-flag-btn,
.remove-flag-btn {
  background: none;
  border: none;
  padding: 2px 4px;
  cursor: pointer;
  font-size: 12px;
  border-radius: 2px;
  transition: background-color 0.2s;
}

.change-flag-btn:hover {
  background-color: #e3f2fd;
}

.remove-flag-btn:hover {
  background-color: #ffebee;
}

@media (max-width: 768px) {
  .flag-emoji {
    font-size: 18px;
  }
  
  .flag-text {
    font-size: 12px;
  }
  
  .flag-actions {
    right: -50px;
  }
}
</style>