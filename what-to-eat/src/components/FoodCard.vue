<template>
  <div class="food-card" :class="{ 'flipped': showDetail }">
    <div class="card-inner">
      <!-- 正面 -->
      <div class="card-front">
        <div class="food-emoji">{{ food.emoji }}</div>
        <h3 class="food-name">{{ food.name }}</h3>
        <div class="food-tags">
          <span v-for="tag in displayTags" :key="tag" class="food-tag">{{ tag }}</span>
        </div>
        <div class="food-meta">
          <span class="meta-item">
            <span class="meta-icon">💰</span>
            {{ food.price }}
          </span>
          <span class="meta-item">
            <span class="meta-icon">🔥</span>
            {{ food.calories }}
          </span>
        </div>
        <button class="detail-btn" @click.stop="showDetail = true">
          查看详情
        </button>
      </div>
      
      <!-- 背面 -->
      <div class="card-back">
        <h4>{{ food.name }}</h4>
        <p class="food-description">{{ food.description }}</p>
        <div class="food-details">
          <div class="detail-item">
            <span class="detail-label">分类</span>
            <span class="detail-value">{{ food.category }}</span>
          </div>
          <div class="detail-item">
            <span class="detail-label">价格</span>
            <span class="detail-value">{{ food.price }}</span>
          </div>
          <div class="detail-item">
            <span class="detail-label">热量</span>
            <span class="detail-value">{{ food.calories }}</span>
          </div>
        </div>
        <div class="all-tags">
          <span v-for="tag in food.tags" :key="tag" class="tag-item">#{{ tag }}</span>
        </div>
        <button class="back-btn" @click.stop="showDetail = false">
          返回
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  food: {
    type: Object,
    required: true
  }
})

const showDetail = ref(false)

const displayTags = computed(() => {
  return props.food.tags.slice(0, 3)
})
</script>

<style scoped>
.food-card {
  width: 280px;
  height: 380px;
  perspective: 1000px;
  cursor: pointer;
}

.card-inner {
  position: relative;
  width: 100%;
  height: 100%;
  transition: transform 0.6s;
  transform-style: preserve-3d;
}

.food-card.flipped .card-inner {
  transform: rotateY(180deg);
}

.card-front, .card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  border-radius: 24px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  background: white;
  box-shadow: 0 10px 40px rgba(0,0,0,0.1);
}

.card-back {
  transform: rotateY(180deg);
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.food-emoji {
  font-size: 80px;
  margin-bottom: 16px;
  animation: float 3s ease-in-out infinite;
}

.food-name {
  font-size: 24px;
  font-weight: 700;
  color: #2C3E50;
  margin-bottom: 12px;
}

.food-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  justify-content: center;
  margin-bottom: 16px;
}

.food-tag {
  padding: 6px 12px;
  background: #f0f0f0;
  border-radius: 16px;
  font-size: 12px;
  color: #666;
}

.food-meta {
  display: flex;
  gap: 20px;
  margin-bottom: 20px;
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 14px;
  color: #666;
}

.meta-icon {
  font-size: 16px;
}

.detail-btn, .back-btn {
  margin-top: auto;
  padding: 12px 32px;
  border: none;
  border-radius: 25px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.detail-btn {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  color: white;
}

.detail-btn:hover {
  transform: scale(1.05);
  box-shadow: 0 5px 20px rgba(245, 87, 108, 0.4);
}

.back-btn {
  background: white;
  color: #764ba2;
}

.back-btn:hover {
  transform: scale(1.05);
}

/* 背面样式 */
.card-back h4 {
  font-size: 22px;
  margin-bottom: 12px;
}

.food-description {
  text-align: center;
  font-size: 14px;
  opacity: 0.9;
  margin-bottom: 20px;
  line-height: 1.6;
}

.food-details {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 20px;
}

.detail-item {
  display: flex;
  justify-content: space-between;
  padding: 8px 0;
  border-bottom: 1px solid rgba(255,255,255,0.2);
}

.detail-label {
  opacity: 0.8;
  font-size: 14px;
}

.detail-value {
  font-weight: 600;
  font-size: 14px;
}

.all-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  justify-content: center;
  margin-bottom: 16px;
}

.tag-item {
  padding: 4px 10px;
  background: rgba(255,255,255,0.2);
  border-radius: 12px;
  font-size: 12px;
}

@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-10px); }
}

@media (max-width: 768px) {
  .food-card {
    width: 240px;
    height: 340px;
  }
  
  .food-emoji {
    font-size: 60px;
  }
  
  .food-name {
    font-size: 20px;
  }
}
</style>
