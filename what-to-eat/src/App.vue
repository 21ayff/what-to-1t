<template>
  <div class="app">
    <!-- 温暖橙色背景 -->
    <div class="warm-bg">
      <div class="gradient-orb orb-1"></div>
      <div class="gradient-orb orb-2"></div>
      <div class="gradient-orb orb-3"></div>
    </div>
    
    <!-- 漂浮美食emoji -->
    <div class="bg-animation">
      <div v-for="i in 25" :key="i" class="floating-emoji" :style="getFloatingStyle(i)">
        {{ getRandomEmoji() }}
      </div>
    </div>
    
    <!-- 头部导航 -->
    <header class="header">
      <div class="header-content">
        <div class="logo">
          <div class="logo-icon">
            <span class="logo-emoji">🍽️</span>
            <div class="steam steam-1"></div>
            <div class="steam steam-2"></div>
          </div>
          <div class="logo-text">
            <h1>今天吃什么</h1>
            <span class="logo-tagline">让每一餐都充满期待</span>
          </div>
        </div>
        <nav class="nav">
          <button
            v-for="tab in tabs"
            :key="tab.id"
            class="nav-btn"
            :class="{ 'active': currentTab === tab.id }"
            @click="currentTab = tab.id"
          >
            <span class="nav-icon">{{ tab.icon }}</span>
            <span class="nav-text">{{ tab.name }}</span>
            <span v-if="currentTab === tab.id" class="nav-glow"></span>
          </button>
        </nav>
      </div>
    </header>
    
    <!-- 主内容区 -->
    <main class="main">
      <!-- 首页 - 智能推荐 -->
      <section v-if="currentTab === 'recommend'" class="section">
        <div class="hero">
          <div class="hero-badge">
            <span class="badge-icon">🔥</span>
            <span>超 216 道美食等你探索</span>
          </div>
          <h2 class="hero-title">
            <span class="title-highlight">不知道吃什么？</span>
            <br>让AI来帮你决定！
          </h2>
          <p class="hero-subtitle">结合多维度分析，为你推荐最适合的美食</p>
          <div class="hero-stats">
            <div class="stat-item">
              <span class="stat-num">216</span>
              <span class="stat-label">道美食</span>
            </div>
            <div class="stat-item">
              <span class="stat-num">12</span>
              <span class="stat-label">个分类</span>
            </div>
            <div class="stat-item">
              <span class="stat-num">7</span>
              <span class="stat-label">个维度</span>
            </div>
          </div>
        </div>
        
        <!-- 推荐流程 -->
        <div class="recommend-flow">
          <div v-if="step === 'select'" class="select-step">
            <div class="step-header">
              <div class="step-icon">🎯</div>
              <h3>选择你的偏好</h3>
              <p>告诉我们你的情况，越详细推荐越准确哦~</p>
            </div>
            
            <ScenarioSelector
              v-for="(scenario, key) in scenarios"
              :key="key"
              :scenario="scenario"
              v-model="preferences[key]"
            />
            
            <button class="recommend-btn" @click="getRecommendation">
              <span class="btn-icon">✨</span>
              <span>获取推荐</span>
              <div class="btn-shine"></div>
            </button>
          </div>
          
          <div v-else-if="step === 'loading'" class="loading-step">
            <div class="loading-animation">
              <div class="loading-ring"></div>
              <div class="loading-plate">
                <span>🍽️</span>
                <div class="plate-steam steam-1"></div>
                <div class="plate-steam steam-2"></div>
                <div class="plate-steam steam-3"></div>
              </div>
              <div class="loading-food" v-for="(food, i) in loadingFoods" :key="i" :style="{ animationDelay: `${i * 0.15}s` }">
                {{ food }}
              </div>
            </div>
            <p class="loading-text">正在分析你的口味...</p>
            <p class="loading-quote">{{ currentQuote }}</p>
          </div>
          
          <div v-else-if="step === 'result'" class="result-step">
            <div class="result-header">
              <span class="result-badge">
                <span class="badge-star">⭐</span>
                为你推荐
              </span>
              <h3>根据你的选择，最适合的是</h3>
            </div>
            
            <FoodCard :food="recommendedFood" />
            
            <div class="result-actions">
              <button class="action-btn primary" @click="acceptRecommendation">
                <span>😋</span> 就吃这个！
              </button>
              <button class="action-btn secondary" @click="getAnother">
                <span>🔄</span> 换一个
              </button>
              <button class="action-btn secondary" @click="reset">
                <span>🔙</span> 重新选择
              </button>
            </div>
            
            <!-- 推荐理由 -->
            <div class="reason-card">
              <h4>
                <span class="reason-icon-main">💡</span>
                为什么推荐这个？
              </h4>
              <ul>
                <li v-for="(reason, i) in recommendationReasons" :key="i">
                  <span class="reason-icon">✓</span>
                  {{ reason }}
                </li>
              </ul>
            </div>
          </div>
        </div>
        
        <!-- 热门推荐 -->
        <div class="popular-section">
          <h3 class="section-title">
            <span class="title-icon">🔥</span>
            <span class="title-text">热门美食</span>
            <span class="title-line"></span>
          </h3>
          <div class="food-scroll">
            <FoodCard
              v-for="food in popularFoods"
              :key="food.id"
              :food="food"
              class="scroll-card"
            />
          </div>
        </div>
      </section>
      
      <!-- 趣味游戏 -->
      <section v-if="currentTab === 'games'" class="section">
        <div class="hero">
          <h2 class="hero-title">
            <span class="title-highlight">趣味游戏</span>
          </h2>
          <p class="hero-subtitle">用游戏的方式决定今天吃什么！</p>
        </div>
        
        <div class="games-grid">
          <div class="game-tabs">
            <button
              v-for="game in gameList"
              :key="game.id"
              class="game-tab"
              :class="{ 'active': currentGame === game.id }"
              @click="currentGame = game.id"
            >
              <span class="tab-icon">{{ game.icon }}</span>
              <span class="tab-name">{{ game.name }}</span>
            </button>
          </div>
          
          <div class="game-content">
            <RouletteGame v-if="currentGame === 'roulette'" />
            <DiceGame v-if="currentGame === 'dice'" />
            <QuickPick v-if="currentGame === 'quick'" />
          </div>
        </div>
      </section>
      
      <!-- 美食图鉴 -->
      <section v-if="currentTab === 'gallery'" class="section">
        <div class="hero">
          <h2 class="hero-title">
            <span class="title-highlight">美食图鉴</span>
          </h2>
          <p class="hero-subtitle">探索216道美食，找到你的最爱</p>
        </div>
        
        <!-- 筛选器 -->
        <div class="filter-bar">
          <div class="filter-tags">
            <button
              class="filter-tag"
              :class="{ 'active': selectedCategory === 'all' }"
              @click="selectedCategory = 'all'"
            >
              <span class="tag-dot"></span>
              全部
            </button>
            <button
              v-for="cat in categories"
              :key="cat"
              class="filter-tag"
              :class="{ 'active': selectedCategory === cat }"
              @click="selectedCategory = cat"
            >
              <span class="tag-dot"></span>
              {{ cat }}
            </button>
          </div>
          <div class="search-box">
            <input
              v-model="searchQuery"
              type="text"
              placeholder="搜索美食..."
              class="search-input"
            >
            <span class="search-icon">🔍</span>
          </div>
        </div>
        
        <!-- 美食网格 -->
        <div class="food-grid">
          <FoodCard
            v-for="food in filteredFoods"
            :key="food.id"
            :food="food"
          />
        </div>
      </section>
      
      <!-- 我的 -->
      <section v-if="currentTab === 'profile'" class="section">
        <div class="profile-header">
          <div class="avatar">
            <span>😋</span>
            <div class="avatar-ring"></div>
          </div>
          <h2>美食探险家</h2>
          <p>已探索 {{ exploredCount }} 种美食</p>
        </div>
        
        <div class="stats-grid">
          <div class="stat-card">
            <span class="stat-number">{{ stats.total }}</span>
            <span class="stat-label">总推荐</span>
          </div>
          <div class="stat-card">
            <span class="stat-number">{{ stats.accepted }}</span>
            <span class="stat-label">已接受</span>
          </div>
          <div class="stat-card">
            <span class="stat-number">{{ stats.challenges }}</span>
            <span class="stat-label">完成挑战</span>
          </div>
        </div>
        
        <div class="badges-section">
          <h3>获得徽章</h3>
          <div class="badges-grid">
            <div v-for="badge in badges" :key="badge.id" class="badge-item" :class="{ 'earned': badge.earned }">
              <span class="badge-icon">{{ badge.icon }}</span>
              <span class="badge-name">{{ badge.name }}</span>
            </div>
          </div>
        </div>
        
        <div class="history-section">
          <h3>最近推荐</h3>
          <div class="history-list">
            <div v-for="(item, i) in history" :key="i" class="history-item">
              <span class="history-emoji">{{ item.emoji }}</span>
              <div class="history-info">
                <span class="history-name">{{ item.name }}</span>
                <span class="history-date">{{ item.date }}</span>
              </div>
              <span class="history-status" :class="item.status">{{ item.statusText }}</span>
            </div>
          </div>
        </div>
      </section>
    </main>
    
    <!-- 底部 -->
    <footer class="footer">
      <div class="footer-content">
        <span class="footer-emoji">🍽️</span>
        <p>今天吃什么 - 让每一餐都充满期待</p>
        <span class="footer-hearts">❤️ 🧡 💛</span>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { foods, scenarios, recommendationQuotes, challenges } from './data/foods.js'
import FoodCard from './components/FoodCard.vue'
import ScenarioSelector from './components/ScenarioSelector.vue'
import RouletteGame from './components/RouletteGame.vue'
import DiceGame from './components/DiceGame.vue'
import QuickPick from './components/QuickPick.vue'

// 标签页
const tabs = [
  { id: 'recommend', name: '智能推荐', icon: '✨' },
  { id: 'games', name: '趣味游戏', icon: '🎮' },
  { id: 'gallery', name: '美食图鉴', icon: '📚' },
  { id: 'profile', name: '我的', icon: '👤' }
]

const currentTab = ref('recommend')

// 推荐流程
const step = ref('select')
const preferences = ref({
  mealTime: '',
  mood: '',
  weather: '',
  diningAlone: '',
  flavor: '',
  budget: '',
  health: ''
})

const recommendedFood = ref(null)
const recommendationReasons = ref([])
const currentQuote = ref('')
const loadingFoods = ['🍜', '🍕', '🍱', '🥗', '🍔', '🍣']

// 游戏
const gameList = [
  { id: 'roulette', name: '美食转盘', icon: '🎯' },
  { id: 'dice', name: '骰子挑战', icon: '🎲' },
  { id: 'quick', name: '快问快答', icon: '⚡' }
]
const currentGame = ref('roulette')

// 图鉴筛选
const selectedCategory = ref('all')
const searchQuery = ref('')
const categories = ['中式', '西式', '美式', '意大利', '日式', '韩式', '印度', '法国', '地中海', '墨西哥', '东南亚', '健康', '便捷']

const filteredFoods = computed(() => {
  let result = foods
  if (selectedCategory.value !== 'all') {
    result = result.filter(f => f.category === selectedCategory.value || f.tags.includes(selectedCategory.value))
  }
  if (searchQuery.value) {
    result = result.filter(f => f.name.includes(searchQuery.value) || f.tags.some(t => t.includes(searchQuery.value)))
  }
  return result
})

const popularFoods = computed(() => {
  return foods.slice(0, 5)
})

// 个人中心数据
const exploredCount = ref(12)
const stats = ref({ total: 25, accepted: 18, challenges: 3 })
const badges = ref([
  { id: 1, name: '初尝者', icon: '🌟', earned: true },
  { id: 2, name: '美食家', icon: '🏆', earned: true },
  { id: 3, name: '探险家', icon: '🔍', earned: true },
  { id: 4, name: '挑战者', icon: '💪', earned: false },
  { id: 5, name: '分享达人', icon: '❤️', earned: false },
  { id: 6, name: '大厨', icon: '👨‍🍳', earned: false }
])
const history = ref([
  { emoji: '🍜', name: '兰州拉面', date: '今天', status: 'accepted', statusText: '已接受' },
  { emoji: '🍕', name: '披萨', date: '昨天', status: 'skipped', statusText: '已跳过' },
  { emoji: '🥗', name: '沙拉', date: '2天前', status: 'accepted', statusText: '已接受' }
])

// 背景动画
const foodEmojis = ['🍜', '🍕', '🍱', '🥗', '🍔', '🍣', '🍰', '🍩', '🍪', '🍿', '🌮', '🥘', '🍖', '🥞']
const getRandomEmoji = () => foodEmojis[Math.floor(Math.random() * foodEmojis.length)]
const getFloatingStyle = (i) => ({
  left: `${Math.random() * 100}%`,
  top: `${Math.random() * 100}%`,
  animationDelay: `${Math.random() * 5}s`,
  animationDuration: `${10 + Math.random() * 10}s`,
  fontSize: `${20 + Math.random() * 30}px`,
  opacity: 0.08 + Math.random() * 0.15
})

// 推荐逻辑
const getRecommendation = () => {
  step.value = 'loading'
  currentQuote.value = recommendationQuotes[Math.floor(Math.random() * recommendationQuotes.length)]
  
  setTimeout(() => {
    // 基于偏好的推荐算法
    let candidates = [...foods]
    const reasons = []
    
    // 根据用餐时段筛选
    if (preferences.value.mealTime) {
      const timeFiltered = candidates.filter(f => f.tags.includes(preferences.value.mealTime))
      if (timeFiltered.length > 0) {
        candidates = timeFiltered
        reasons.push(`适合${preferences.value.mealTime}`)
      }
    }
    
    // 根据口味筛选
    if (preferences.value.flavor) {
      const flavorFiltered = candidates.filter(f => f.tags.includes(preferences.value.flavor))
      if (flavorFiltered.length > 0) {
        candidates = flavorFiltered
        reasons.push(`符合你${preferences.value.flavor === '辣' ? '爱吃辣' : preferences.value.flavor === '清淡' ? '喜欢清淡' : '的口味偏好'}`)
      }
    }
    
    // 根据预算筛选
    if (preferences.value.budget) {
      const budgetFiltered = candidates.filter(f => f.price === preferences.value.budget)
      if (budgetFiltered.length > 0) {
        candidates = budgetFiltered
        reasons.push(`符合你的预算范围`)
      }
    }
    
    // 根据人数筛选
    if (preferences.value.diningAlone) {
      const diningFiltered = candidates.filter(f => f.tags.includes(preferences.value.diningAlone))
      if (diningFiltered.length > 0) {
        candidates = diningFiltered
        reasons.push(`适合${preferences.value.diningAlone === '一人食' ? '一个人吃' : preferences.value.diningAlone === '聚餐' ? '朋友聚餐' : preferences.value.diningAlone === '约会' ? '约会场景' : '家庭聚餐'}`)
      }
    }
    
    // 根据天气筛选
    if (preferences.value.weather) {
      if (preferences.value.weather === '寒冷') {
        const hotFoods = candidates.filter(f => f.tags.includes('热') || f.tags.includes('火锅'))
        if (hotFoods.length > 0) {
          candidates = hotFoods
          reasons.push('天气寒冷，推荐热乎乎的食物')
        }
      } else if (preferences.value.weather === '炎热') {
        const coldFoods = candidates.filter(f => f.tags.includes('冷') || f.tags.includes('清淡'))
        if (coldFoods.length > 0) {
          candidates = coldFoods
          reasons.push('天气炎热，推荐清爽的食物')
        }
      }
    }
    
    // 根据心情筛选
    if (preferences.value.mood) {
      if (preferences.value.mood === '难过') {
        const comfortFoods = candidates.filter(f => f.tags.includes('甜') || f.tags.includes('快乐'))
        if (comfortFoods.length > 0) {
          candidates = comfortFoods
          reasons.push('吃点甜的，心情会好起来')
        }
      } else if (preferences.value.mood === '疲惫') {
        const energyFoods = candidates.filter(f => f.calories === '高' || f.tags.includes('主食'))
        if (energyFoods.length > 0) {
          candidates = energyFoods
          reasons.push('补充能量，恢复元气')
        }
      }
    }
    
    // 根据健康需求筛选
    if (preferences.value.health && preferences.value.health !== '无要求') {
      if (preferences.value.health === '低卡') {
        const lowCal = candidates.filter(f => f.calories === '低')
        if (lowCal.length > 0) {
          candidates = lowCal
          reasons.push('低卡健康，适合减脂')
        }
      } else if (preferences.value.health === '高蛋白') {
        const highProtein = candidates.filter(f => f.tags.includes('高蛋白') || f.tags.includes('肉'))
        if (highProtein.length > 0) {
          candidates = highProtein
          reasons.push('高蛋白，健身友好')
        }
      }
    }
    
    // 随机选择一个
    recommendedFood.value = candidates[Math.floor(Math.random() * candidates.length)]
    recommendationReasons.value = reasons.length > 0 ? reasons : ['随机推荐，尝尝新口味！']
    step.value = 'result'
  }, 2500)
}

const getAnother = () => {
  getRecommendation()
}

const acceptRecommendation = () => {
  stats.value.accepted++
  alert(`太棒了！去享用${recommendedFood.value.name}吧！😋`)
}

const reset = () => {
  step.value = 'select'
  preferences.value = {
    mealTime: '',
    mood: '',
    weather: '',
    diningAlone: '',
    flavor: '',
    budget: '',
    health: ''
  }
}
</script>

<style scoped>
.app {
  min-height: 100vh;
  position: relative;
  background: linear-gradient(180deg, #FFFAF5 0%, #FFF3E0 50%, #FFE8D6 100%);
}

/* 温暖背景光晕 */
.warm-bg {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  overflow: hidden;
  z-index: 0;
}

.gradient-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.5;
}

.orb-1 {
  width: 600px;
  height: 600px;
  background: radial-gradient(circle, rgba(255, 179, 71, 0.4) 0%, transparent 70%);
  top: -200px;
  right: -200px;
  animation: float 8s ease-in-out infinite;
}

.orb-2 {
  width: 500px;
  height: 500px;
  background: radial-gradient(circle, rgba(255, 140, 66, 0.3) 0%, transparent 70%);
  bottom: 10%;
  left: -150px;
  animation: float 10s ease-in-out infinite reverse;
}

.orb-3 {
  width: 400px;
  height: 400px;
  background: radial-gradient(circle, rgba(250, 163, 7, 0.25) 0%, transparent 70%);
  top: 40%;
  right: 10%;
  animation: float 12s ease-in-out infinite;
}

/* 背景动画 */
.bg-animation {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  overflow: hidden;
  z-index: 0;
}

.floating-emoji {
  position: absolute;
  animation: float-around linear infinite;
  user-select: none;
}

@keyframes float-around {
  0% {
    transform: translateY(100vh) rotate(0deg);
    opacity: 0;
  }
  10% {
    opacity: 0.15;
  }
  90% {
    opacity: 0.15;
  }
  100% {
    transform: translateY(-100px) rotate(360deg);
    opacity: 0;
  }
}

/* 头部 */
.header {
  position: sticky;
  top: 0;
  background: rgba(255, 250, 245, 0.95);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(255, 140, 66, 0.1);
  z-index: 100;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 16px 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-icon {
  position: relative;
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #FF8C42 0%, #FF6B35 100%);
  border-radius: 16px;
  box-shadow: 0 4px 15px rgba(255, 140, 66, 0.3);
}

.logo-emoji {
  font-size: 28px;
  z-index: 1;
}

.steam {
  position: absolute;
  width: 4px;
  height: 15px;
  background: linear-gradient(to top, rgba(255,255,255,0.6), transparent);
  border-radius: 2px;
  animation: steam 2s ease-out infinite;
}

.steam-1 {
  left: 12px;
  top: -5px;
  animation-delay: 0s;
}

.steam-2 {
  right: 12px;
  top: -8px;
  animation-delay: 0.5s;
}

@keyframes steam {
  0% { transform: translateY(0) scale(1); opacity: 0.6; }
  100% { transform: translateY(-20px) scale(1.5); opacity: 0; }
}

.logo-text {
  display: flex;
  flex-direction: column;
}

.logo h1 {
  font-size: 24px;
  font-weight: 800;
  background: linear-gradient(135deg, #E85D04 0%, #FF8C42 50%, #F48C06 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: -0.5px;
}

.logo-tagline {
  font-size: 12px;
  color: #FF8C42;
  opacity: 0.8;
}

.nav {
  display: flex;
  gap: 8px;
}

.nav-btn {
  position: relative;
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 20px;
  border: none;
  border-radius: 25px;
  background: transparent;
  color: #8B5A2B;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  overflow: hidden;
}

.nav-btn:hover {
  background: rgba(255, 140, 66, 0.1);
  color: #E85D04;
}

.nav-btn.active {
  background: linear-gradient(135deg, #FF8C42 0%, #FF6B35 100%);
  color: white;
  box-shadow: 0 4px 15px rgba(255, 140, 66, 0.4);
}

.nav-icon {
  font-size: 16px;
}

.nav-glow {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at center, rgba(255,255,255,0.3) 0%, transparent 70%);
  opacity: 0;
  transition: opacity 0.3s;
}

.nav-btn.active .nav-glow {
  opacity: 1;
}

/* 主内容 */
.main {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 24px;
  position: relative;
  z-index: 1;
}

.section {
  animation: fadeIn 0.5s ease-out;
}

/* Hero区域 */
.hero {
  text-align: center;
  margin-bottom: 48px;
  padding: 20px 0;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 20px;
  background: linear-gradient(135deg, rgba(255, 140, 66, 0.1) 0%, rgba(255, 107, 53, 0.1) 100%);
  border: 1px solid rgba(255, 140, 66, 0.2);
  border-radius: 50px;
  font-size: 14px;
  color: #E85D04;
  margin-bottom: 20px;
  font-weight: 500;
}

.badge-icon {
  font-size: 16px;
}

.hero-title {
  font-size: 42px;
  font-weight: 800;
  color: #2D1B14;
  line-height: 1.3;
  margin-bottom: 16px;
}

.title-highlight {
  background: linear-gradient(135deg, #E85D04 0%, #FF8C42 50%, #F48C06 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-subtitle {
  font-size: 18px;
  color: #8B5A2B;
  margin-bottom: 24px;
  opacity: 0.8;
}

.hero-stats {
  display: flex;
  justify-content: center;
  gap: 40px;
  margin-top: 24px;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.stat-num {
  font-size: 32px;
  font-weight: 800;
  background: linear-gradient(135deg, #FF8C42 0%, #FF6B35 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.stat-label {
  font-size: 14px;
  color: #8B5A2B;
}

/* 推荐流程 */
.recommend-flow {
  max-width: 800px;
  margin: 0 auto 64px;
}

.select-step {
  animation: fadeIn 0.5s ease-out;
}

.step-header {
  text-align: center;
  margin-bottom: 32px;
}

.step-icon {
  font-size: 48px;
  margin-bottom: 12px;
  display: inline-block;
  animation: food-bounce 2s ease-in-out infinite;
}

.step-header h3 {
  font-size: 26px;
  font-weight: 700;
  color: #2D1B14;
  margin-bottom: 8px;
}

.step-header p {
  color: #8B5A2B;
  font-size: 15px;
}

.recommend-btn {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  width: 100%;
  padding: 20px;
  margin-top: 32px;
  background: linear-gradient(135deg, #FF8C42 0%, #FF6B35 50%, #E85D04 100%);
  color: white;
  border: none;
  border-radius: 16px;
  font-size: 18px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 8px 30px rgba(255, 140, 66, 0.4);
  overflow: hidden;
}

.recommend-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 40px rgba(255, 140, 66, 0.5);
}

.btn-shine {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
  transition: left 0.5s;
}

.recommend-btn:hover .btn-shine {
  left: 100%;
}

.btn-icon {
  font-size: 24px;
}

/* 加载动画 */
.loading-step {
  text-align: center;
  padding: 64px 0;
}

.loading-animation {
  position: relative;
  width: 220px;
  height: 220px;
  margin: 0 auto 32px;
}

.loading-ring {
  position: absolute;
  inset: 0;
  border: 4px solid rgba(255, 140, 66, 0.1);
  border-top-color: #FF8C42;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

.loading-plate {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 80px;
  animation: pulse 1.5s ease-in-out infinite;
}

.plate-steam {
  position: absolute;
  width: 6px;
  height: 20px;
  background: linear-gradient(to top, rgba(255,140,66,0.4), transparent);
  border-radius: 3px;
  animation: steam 1.5s ease-out infinite;
}

.plate-steam.steam-1 {
  left: 20px;
  top: -10px;
  animation-delay: 0s;
}

.plate-steam.steam-2 {
  left: 50%;
  transform: translateX(-50%);
  top: -15px;
  animation-delay: 0.3s;
}

.plate-steam.steam-3 {
  right: 20px;
  top: -10px;
  animation-delay: 0.6s;
}

.loading-food {
  position: absolute;
  font-size: 32px;
  animation: orbit 2s linear infinite;
}

.loading-food:nth-child(3) { animation-delay: 0s; }
.loading-food:nth-child(4) { animation-delay: 0.25s; }
.loading-food:nth-child(5) { animation-delay: 0.5s; }
.loading-food:nth-child(6) { animation-delay: 0.75s; }
.loading-food:nth-child(7) { animation-delay: 1s; }
.loading-food:nth-child(8) { animation-delay: 1.25s; }

@keyframes orbit {
  0% {
    transform: rotate(0deg) translateX(90px) rotate(0deg);
    top: 50%;
    left: 50%;
  }
  100% {
    transform: rotate(360deg) translateX(90px) rotate(-360deg);
    top: 50%;
    left: 50%;
  }
}

.loading-text {
  font-size: 22px;
  font-weight: 700;
  color: #2D1B14;
  margin-bottom: 12px;
}

.loading-quote {
  font-size: 15px;
  color: #8B5A2B;
  font-style: italic;
  opacity: 0.8;
}

/* 结果步骤 */
.result-step {
  text-align: center;
  animation: fadeIn 0.5s ease-out;
}

.result-header {
  margin-bottom: 32px;
}

.result-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 24px;
  background: linear-gradient(135deg, #FF8C42 0%, #FF6B35 100%);
  color: white;
  border-radius: 50px;
  font-size: 15px;
  font-weight: 600;
  margin-bottom: 16px;
  box-shadow: 0 4px 15px rgba(255, 140, 66, 0.3);
}

.badge-star {
  font-size: 18px;
  animation: pulse 1s ease-in-out infinite;
}

.result-header h3 {
  font-size: 20px;
  color: #8B5A2B;
  font-weight: 500;
}

.result-actions {
  display: flex;
  gap: 16px;
  justify-content: center;
  margin-top: 32px;
  flex-wrap: wrap;
}

.action-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 14px 28px;
  border: none;
  border-radius: 50px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.action-btn.primary {
  background: linear-gradient(135deg, #FF8C42 0%, #FF6B35 100%);
  color: white;
  box-shadow: 0 4px 15px rgba(255, 140, 66, 0.4);
}

.action-btn.primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(255, 140, 66, 0.5);
}

.action-btn.secondary {
  background: white;
  color: #8B5A2B;
  border: 2px solid #FFE8D6;
}

.action-btn.secondary:hover {
  border-color: #FF8C42;
  color: #FF8C42;
  background: rgba(255, 140, 66, 0.05);
}

.reason-card {
  max-width: 500px;
  margin: 32px auto 0;
  padding: 28px;
  background: white;
  border-radius: 20px;
  text-align: left;
  box-shadow: 0 8px 30px rgba(255, 140, 66, 0.12);
  border: 1px solid rgba(255, 140, 66, 0.1);
}

.reason-card h4 {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 17px;
  font-weight: 700;
  color: #2D1B14;
  margin-bottom: 20px;
}

.reason-icon-main {
  font-size: 22px;
}

.reason-card ul {
  list-style: none;
}

.reason-card li {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 0;
  color: #5C4033;
  border-bottom: 1px solid rgba(255, 140, 66, 0.1);
  font-size: 15px;
}

.reason-card li:last-child {
  border-bottom: none;
}

.reason-icon {
  width: 24px;
  height: 24px;
  background: linear-gradient(135deg, #FF8C42 0%, #FF6B35 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 12px;
  font-weight: bold;
  flex-shrink: 0;
}

/* 热门推荐 */
.popular-section {
  margin-top: 64px;
}

.section-title {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 24px;
  font-weight: 700;
  color: #2D1B14;
  margin-bottom: 24px;
}

.title-icon {
  font-size: 28px;
}

.title-text {
  position: relative;
}

.title-line {
  flex: 1;
  height: 2px;
  background: linear-gradient(90deg, rgba(255, 140, 66, 0.3) 0%, transparent 100%);
  margin-left: 16px;
}

.food-scroll {
  display: flex;
  gap: 24px;
  overflow-x: auto;
  padding: 20px 10px;
  scroll-snap-type: x mandatory;
}

.food-scroll::-webkit-scrollbar {
  height: 6px;
}

.food-scroll::-webkit-scrollbar-track {
  background: rgba(255, 140, 66, 0.1);
  border-radius: 3px;
}

.food-scroll::-webkit-scrollbar-thumb {
  background: linear-gradient(90deg, #FFB347 0%, #FF8C42 100%);
  border-radius: 3px;
}

.scroll-card {
  scroll-snap-align: start;
  flex-shrink: 0;
}

/* 游戏区域 */
.games-grid {
  max-width: 800px;
  margin: 0 auto;
}

.game-tabs {
  display: flex;
  gap: 12px;
  justify-content: center;
  margin-bottom: 32px;
  flex-wrap: wrap;
}

.game-tab {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 14px 24px;
  background: white;
  border: 2px solid #FFE8D6;
  border-radius: 50px;
  font-size: 15px;
  font-weight: 600;
  color: #8B5A2B;
  cursor: pointer;
  transition: all 0.3s ease;
}

.game-tab:hover {
  border-color: #FF8C42;
  color: #FF8C42;
  transform: translateY(-2px);
}

.game-tab.active {
  background: linear-gradient(135deg, #FF8C42 0%, #FF6B35 100%);
  border-color: transparent;
  color: white;
  box-shadow: 0 4px 15px rgba(255, 140, 66, 0.4);
}

.tab-icon {
  font-size: 20px;
}

/* 图鉴筛选 */
.filter-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 32px;
  flex-wrap: wrap;
  gap: 16px;
}

.filter-tags {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.filter-tag {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 20px;
  background: white;
  border: 2px solid #FFE8D6;
  border-radius: 25px;
  font-size: 14px;
  font-weight: 500;
  color: #8B5A2B;
  cursor: pointer;
  transition: all 0.3s ease;
}

.filter-tag:hover {
  border-color: #FF8C42;
  color: #FF8C42;
}

.filter-tag.active {
  background: linear-gradient(135deg, #FF8C42 0%, #FF6B35 100%);
  border-color: transparent;
  color: white;
  box-shadow: 0 4px 12px rgba(255, 140, 66, 0.3);
}

.tag-dot {
  width: 8px;
  height: 8px;
  background: currentColor;
  border-radius: 50%;
  opacity: 0.5;
}

.filter-tag.active .tag-dot {
  opacity: 1;
  background: white;
}

.search-box {
  position: relative;
}

.search-input {
  padding: 12px 20px 12px 44px;
  border: 2px solid #FFE8D6;
  border-radius: 25px;
  font-size: 14px;
  width: 250px;
  transition: all 0.3s ease;
  background: white;
  color: #2D1B14;
}

.search-input:focus {
  outline: none;
  border-color: #FF8C42;
  box-shadow: 0 0 0 3px rgba(255, 140, 66, 0.1);
}

.search-input::placeholder {
  color: #C4A484;
}

.search-icon {
  position: absolute;
  left: 16px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 16px;
  color: #FF8C42;
}

.food-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 32px;
  justify-items: center;
}

/* 个人中心 */
.profile-header {
  text-align: center;
  padding: 48px 0;
}

.avatar {
  position: relative;
  width: 100px;
  height: 100px;
  background: linear-gradient(135deg, #FF8C42 0%, #FF6B35 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 50px;
  margin: 0 auto 20px;
  box-shadow: 0 10px 30px rgba(255, 140, 66, 0.3);
}

.avatar-ring {
  position: absolute;
  inset: -5px;
  border: 3px solid rgba(255, 140, 66, 0.3);
  border-radius: 50%;
  animation: pulse 2s ease-in-out infinite;
}

.profile-header h2 {
  font-size: 28px;
  font-weight: 700;
  color: #2D1B14;
  margin-bottom: 8px;
}

.profile-header p {
  color: #8B5A2B;
  font-size: 16px;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin-bottom: 48px;
}

.stat-card {
  background: white;
  border-radius: 20px;
  padding: 24px;
  text-align: center;
  box-shadow: 0 8px 30px rgba(255, 140, 66, 0.1);
  border: 1px solid rgba(255, 140, 66, 0.1);
  transition: all 0.3s ease;
}

.stat-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px rgba(255, 140, 66, 0.15);
}

.stat-number {
  display: block;
  font-size: 36px;
  font-weight: 800;
  background: linear-gradient(135deg, #FF8C42 0%, #FF6B35 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 8px;
}

.stat-label {
  font-size: 14px;
  color: #8B5A2B;
}

.badges-section, .history-section {
  background: white;
  border-radius: 20px;
  padding: 28px;
  margin-bottom: 24px;
  box-shadow: 0 8px 30px rgba(255, 140, 66, 0.1);
  border: 1px solid rgba(255, 140, 66, 0.1);
}

.badges-section h3, .history-section h3 {
  font-size: 18px;
  font-weight: 700;
  color: #2D1B14;
  margin-bottom: 20px;
}

.badges-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
  gap: 16px;
}

.badge-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  padding: 16px;
  border-radius: 16px;
  background: #FFF3E0;
  opacity: 0.5;
  transition: all 0.3s ease;
}

.badge-item.earned {
  background: linear-gradient(135deg, rgba(255, 140, 66, 0.1) 0%, rgba(255, 107, 53, 0.1) 100%);
  opacity: 1;
  border: 1px solid rgba(255, 140, 66, 0.2);
}

.badge-icon {
  font-size: 32px;
}

.badge-name {
  font-size: 12px;
  font-weight: 600;
  color: #2D1B14;
}

.history-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.history-item {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px;
  background: #FFF8F0;
  border-radius: 12px;
  transition: all 0.3s ease;
}

.history-item:hover {
  background: #FFE8D6;
  transform: translateX(5px);
}

.history-emoji {
  font-size: 32px;
}

.history-info {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.history-name {
  font-weight: 600;
  color: #2D1B14;
}

.history-date {
  font-size: 12px;
  color: #8B5A2B;
}

.history-status {
  padding: 6px 14px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 600;
}

.history-status.accepted {
  background: rgba(255, 140, 66, 0.15);
  color: #E85D04;
}

.history-status.skipped {
  background: rgba(139, 90, 43, 0.1);
  color: #8B5A2B;
}

/* 底部 */
.footer {
  text-align: center;
  padding: 40px 24px;
  border-top: 1px solid rgba(255, 140, 66, 0.1);
  background: linear-gradient(180deg, transparent 0%, rgba(255, 140, 66, 0.05) 100%);
}

.footer-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.footer-emoji {
  font-size: 32px;
  animation: food-bounce 2s ease-in-out infinite;
}

.footer p {
  color: #8B5A2B;
  font-size: 14px;
}

.footer-hearts {
  font-size: 16px;
  letter-spacing: 4px;
}

/* 响应式 */
@media (max-width: 768px) {
  .header-content {
    flex-direction: column;
    gap: 16px;
  }
  
  .nav {
    width: 100%;
    justify-content: center;
  }
  
  .nav-text {
    display: none;
  }
  
  .hero-title {
    font-size: 28px;
  }
  
  .hero-stats {
    gap: 24px;
  }
  
  .stat-num {
    font-size: 24px;
  }
  
  .hero-subtitle {
    font-size: 14px;
  }
  
  .stats-grid {
    grid-template-columns: 1fr;
  }
  
  .filter-bar {
    flex-direction: column;
    align-items: stretch;
  }
  
  .search-input {
    width: 100%;
  }
  
  .food-grid {
    grid-template-columns: 1fr;
  }
  
  .result-actions {
    flex-direction: column;
  }
  
  .action-btn {
    width: 100%;
    justify-content: center;
  }
  
  .game-tabs {
    flex-direction: column;
  }
  
  .game-tab {
    width: 100%;
    justify-content: center;
  }
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

@keyframes food-bounce {
  0%, 100% { transform: scale(1) rotate(0deg); }
  25% { transform: scale(1.1) rotate(-5deg); }
  75% { transform: scale(1.1) rotate(5deg); }
}
</style>
