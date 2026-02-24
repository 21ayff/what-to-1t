<template>
  <div class="scenario-selector">
    <div class="selector-header">
      <span class="selector-icon">{{ scenario.icon }}</span>
      <h3>{{ scenario.title }}</h3>
    </div>
    <div class="options-grid">
      <button
        v-for="option in scenario.options"
        :key="option.value"
        class="option-btn"
        :class="{ 'selected': modelValue === option.value }"
        @click="selectOption(option.value)"
      >
        <span class="option-emoji">{{ option.emoji }}</span>
        <span class="option-label">{{ option.label }}</span>
        <span class="option-desc">{{ option.desc }}</span>
        <span v-if="modelValue === option.value" class="check-mark">✓</span>
      </button>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  scenario: {
    type: Object,
    required: true
  },
  modelValue: {
    type: String,
    default: ''
  }
})

const emit = defineEmits(['update:modelValue'])

const selectOption = (value) => {
  emit('update:modelValue', value)
}
</script>

<style scoped>
.scenario-selector {
  background: white;
  border-radius: 20px;
  padding: 24px;
  margin-bottom: 20px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.08);
}

.selector-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}

.selector-icon {
  font-size: 28px;
}

.selector-header h3 {
  font-size: 18px;
  font-weight: 600;
  color: #2C3E50;
}

.options-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
  gap: 12px;
}

.option-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  padding: 16px 12px;
  border: 2px solid #e0e0e0;
  border-radius: 16px;
  background: white;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
}

.option-btn:hover {
  border-color: #f5576c;
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(245, 87, 108, 0.15);
}

.option-btn.selected {
  border-color: #f5576c;
  background: linear-gradient(135deg, rgba(240, 147, 251, 0.1) 0%, rgba(245, 87, 108, 0.1) 100%);
}

.option-emoji {
  font-size: 32px;
}

.option-label {
  font-size: 14px;
  font-weight: 600;
  color: #2C3E50;
}

.option-desc {
  font-size: 12px;
  color: #999;
  text-align: center;
}

.check-mark {
  position: absolute;
  top: 8px;
  right: 8px;
  width: 20px;
  height: 20px;
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 12px;
  font-weight: bold;
}

@media (max-width: 768px) {
  .scenario-selector {
    padding: 16px;
  }
  
  .options-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 10px;
  }
  
  .option-btn {
    padding: 12px 8px;
  }
  
  .option-emoji {
    font-size: 24px;
  }
  
  .option-label {
    font-size: 13px;
  }
  
  .option-desc {
    font-size: 11px;
  }
}
</style>
