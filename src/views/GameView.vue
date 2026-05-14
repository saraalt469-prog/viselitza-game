<script setup>
import { ref, computed, onMounted } from 'vue'

// ========== СЛОВА ПО КАТЕГОРИЯМ ==========
const categories = {
  '🍎 Фрукты': [
    { word: 'APPLE', hint: 'Красное или зелёное, растёт на дереве' },
    { word: 'BANANA', hint: 'Жёлтый и длинный' },
    { word: 'ORANGE', hint: 'Цвет = название' },
    { word: 'GRAPE', hint: 'Растёт гроздьями' },
    { word: 'MANGO', hint: 'Король фруктов' }
  ],
  '🐕 Животные': [
    { word: 'TIGER', hint: 'Полосатый хищник' },
    { word: 'ELEPHANT', hint: 'Самый большой на суше' },
    { word: 'GIRAFFE', hint: 'Самая длинная шея' },
    { word: 'PENGUIN', hint: 'Не умеет летать, но любит холод' },
    { word: 'DOLPHIN', hint: 'Умный друг моряков' }
  ],
  '🌍 Страны': [
    { word: 'FRANCE', hint: 'Страна Эйфелевой башни' },
    { word: 'JAPAN', hint: 'Страна восходящего солнца' },
    { word: 'BRAZIL', hint: 'Страна футбола и карнавала' },
    { word: 'EGYPT', hint: 'Страна пирамид' },
    { word: 'INDIA', hint: 'Страна чая и йоги' }
  ],
  '💻 Программирование': [
    { word: 'JAVASCRIPT', hint: 'Язык для веба' },
    { word: 'PYTHON', hint: 'Назван в честь комедийного шоу' },
    { word: 'REACT', hint: 'Библиотека от Facebook' },
    { word: 'VUE', hint: 'Прогрессивный фреймворк' },
    { word: 'GITHUB', hint: 'Платформа для кода' }
  ]
}

// алфавит
const alphabet = 'QWERTYUIOPASDFGHJKLZXCVBNM'.split('')

// ========== настройки сложности ==========
const difficultySettings = {
  легкий: { maxErrors: 8, showHint: true },
  средний: { maxErrors: 6, showHint: true },
  сложный: { maxErrors: 4, showHint: false }
}

// ========== ПЕРЕМЕННЫЕ ==========
const currentDifficulty = ref('средний')
const currentCategory = ref('🍎 Фрукты')  // выбранная категория
const currentWordObj = ref({ ...categories['🍎 Фрукты'][0] })
const guessedLetters = ref([])
const errors = ref(0)
const showHint = ref(false)

// ========== СТАТИСТИКА ==========
const stats = ref({
  totalGames: 0,
  wins: 0,
  currentStreak: 0,
  bestStreak: 0
})

// Загрузка статистики
onMounted(() => {
  const savedStats = localStorage.getItem('hangmanStats')
  if (savedStats) {
    stats.value = JSON.parse(savedStats)
  }
})

const saveStats = () => {
  localStorage.setItem('hangmanStats', JSON.stringify(stats.value))
}

// ========== ВЫЧИСЛЯЕМЫЕ СВОЙСТВА ==========
const currentWord = computed(() => currentWordObj.value.word)
const currentHint = computed(() => currentWordObj.value.hint)
const maxErrors = computed(() => difficultySettings[currentDifficulty.value].maxErrors)

const maskedWord = computed(() => {
  return currentWord.value.split('').map((letter, index) => ({
    id: index,
    char: guessedLetters.value.includes(letter) ? letter : '_'
  }))
})

const usedLetters = computed(() => guessedLetters.value)

const gameEnded = computed(() => {
  return gameWon.value || errors.value >= maxErrors.value
})

const gameWon = computed(() => {
  return currentWord.value.split('').every(letter => guessedLetters.value.includes(letter))
})

const message = computed(() => {
  if (gameWon.value) return '🎉 ПОБЕДА! 🎉'
  if (errors.value >= maxErrors.value) return '💀 ВЫ ПРОИГРАЛИ 💀'
  return ''
})

const canShowHint = computed(() => {
  return difficultySettings[currentDifficulty.value].showHint
})

// Список категорий для отображения
const categoryList = computed(() => Object.keys(categories))

// ========== МЕТОДЫ ==========
// Выбрать случайное слово из категории
const getRandomWordFromCategory = (categoryKey) => {
  const categoryWords = categories[categoryKey]
  return { ...categoryWords[Math.floor(Math.random() * categoryWords.length)] }
}

// Сменить категорию
const changeCategory = (category) => {
  if (gameEnded.value) {
    updateStats(gameWon.value)
  }
  currentCategory.value = category
  currentWordObj.value = getRandomWordFromCategory(category)
  guessedLetters.value = []
  errors.value = 0
  showHint.value = false
}

const guessLetter = (letter) => {
  if (gameEnded.value) return
  
  guessedLetters.value.push(letter)
  
  if (!currentWord.value.includes(letter)) {
    errors.value++
  }
}

const updateStats = (isWin) => {
  stats.value.totalGames++
  
  if (isWin) {
    stats.value.wins++
    stats.value.currentStreak++
    if (stats.value.currentStreak > stats.value.bestStreak) {
      stats.value.bestStreak = stats.value.currentStreak
    }
  } else {
    stats.value.currentStreak = 0
  }
  
  saveStats()
}

const resetGame = () => {
  if (gameEnded.value) {
    updateStats(gameWon.value)
  }
  
  currentWordObj.value = getRandomWordFromCategory(currentCategory.value)
  guessedLetters.value = []
  errors.value = 0
  showHint.value = false
}

const changeDifficulty = (difficulty) => {
  if (gameEnded.value) {
    updateStats(gameWon.value)
  }
  
  currentDifficulty.value = difficulty
  currentWordObj.value = getRandomWordFromCategory(currentCategory.value)
  guessedLetters.value = []
  errors.value = 0
  showHint.value = false
}

const toggleHint = () => {
  showHint.value = !showHint.value
}

const resetStats = () => {
  stats.value = {
    totalGames: 0,
    wins: 0,
    currentStreak: 0,
    bestStreak: 0
  }
  saveStats()
}
</script>

<template>
  <div class="game">
    <h1>Виселица</h1>
    
    <!-- ========== СТАТИСТИКА ========== -->
    <div class="stats">
      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-value">{{ stats.totalGames }}</div>
          <div class="stat-label">Всего игр</div>
        </div>
        <div class="stat-card">
          <div class="stat-value">{{ stats.wins }}</div>
          <div class="stat-label">Побед</div>
        </div>
        <div class="stat-card">
          <div class="stat-value">{{ stats.currentStreak }}</div>
          <div class="stat-label">Текущая серия</div>
        </div>
        <div class="stat-card best">
          <div class="stat-value">🏆 {{ stats.bestStreak }}</div>
          <div class="stat-label">Лучший результат</div>
        </div>
      </div>
      <button @click="resetStats" class="reset-stats-btn" title="Сбросить статистику">
        🗑️ Сбросить статистику
      </button>
    </div>
    
    <!-- ========== ВЫБОР КАТЕГОРИИ ========== -->
    <div class="category-selector">
      <h3>Выберите категорию:</h3>
      <div class="category-buttons">
        <button
          v-for="cat in categoryList"
          :key="cat"
          @click="changeCategory(cat)"
          :class="{ active: currentCategory === cat }"
          class="category-btn"
        >
          {{ cat }}
        </button>
      </div>
    </div>
    
    <!-- ========== ВЫБОР СЛОЖНОСТИ ========== -->
    <div class="difficulty">
      <span class="label">Сложность:</span>
      <button 
        v-for="dif in ['легкий', 'средний', 'сложный']" 
        :key="dif"
        @click="changeDifficulty(dif)"
        :class="{ active: currentDifficulty === dif }"
      >
        {{ dif }}
      </button>
    </div>
    
    <!-- Картинка виселицы -->
    <img :src="`/images/hangman-${errors}.png`" alt="Виселица" class="gallows-img">
    
    <!-- Количество ошибок -->
    <p>Ошибок: {{ errors }} / {{ maxErrors }}</p>
    
    <!-- ========== ПОДСКАЗКА ========== -->
    <div v-if="canShowHint" class="hint-section">
      <button @click="toggleHint" class="hint-btn">📖 Подсказка</button>
      <div v-if="showHint" class="hint-text">
        Подсказка: {{ currentHint }}
      </div>
    </div>
    
    <!-- Загаданное слово -->
    <div class="word">
      <span v-for="letter in maskedWord" :key="letter.id" class="letter">
        {{ letter.char }}
      </span>
    </div>
    
    <!-- Сообщение о победе/поражении -->
    <div v-if="gameEnded" class="message">
      <h2>{{ message }}</h2>
      <p>Слово: {{ currentWord }}</p>
      <p v-if="!gameWon">Подсказка: {{ currentHint }}</p>
      <button @click="resetGame">Новая игра</button>
    </div>
    
    <!-- Клавиатура -->
    <div v-if="!gameEnded" class="keyboard">
      <button 
        v-for="letter in alphabet" 
        :key="letter"
        @click="guessLetter(letter)"
        :disabled="usedLetters.includes(letter)"
      >
        {{ letter }}
      </button>
    </div>
  </div>
</template>

<style scoped>
.game {
  text-align: center;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

/* ========== СТАТИСТИКА ========== */
.stats {
  background: #f5f5f5;
  border-radius: 12px;
  padding: 15px;
  margin-bottom: 20px;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 15px;
  margin-bottom: 10px;
}

.stat-card {
  background: white;
  padding: 10px;
  border-radius: 8px;
  text-align: center;
}

.stat-card.best {
  background: linear-gradient(135deg, #ffd700, #ffed4e);
}

.stat-value {
  font-size: 24px;
  font-weight: bold;
  color: #333;
}

.stat-label {
  font-size: 12px;
  color: #666;
  margin-top: 5px;
}

.reset-stats-btn {
  background: #dc3545;
  color: white;
  font-size: 12px;
  padding: 5px 10px;
  margin-top: 5px;
}

.reset-stats-btn:hover {
  background: #c82333;
}
/* ========== КАТЕГОРИИ ========== */
.category-selector {
  margin: 20px 0;
  padding: 15px;
  background: #f9f9f9;
  border-radius: 12px;
}

.category-selector h3 {
  margin: 0 0 10px 0;
  font-size: 16px;
  color: #555;
}

.category-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  justify-content: center;
}

.category-btn {
  padding: 8px 16px;
  background: #e0e0e0;
  color: #333;
  font-size: 16px;
}

.category-btn.active {
  background: #42b983;
  color: white;
}

/* ========== СЛОЖНОСТЬ ========== */
.difficulty {
  margin: 20px 0;
  display: flex;
  gap: 10px;
  justify-content: center;
  align-items: center;
}

.difficulty .label {
  font-size: 14px;
  color: #666;
}

.difficulty button {
  padding: 8px 16px;
  background: #ddd;
  color: #333;
}

.difficulty button.active {
  background: #42b983;
  color: white;
}

/* -------------------------- */
.gallows-img {
  width: 300px;
  height: auto;
  margin: 20px 0;
}

.word {
  font-size: 40px;
  font-family: monospace;
  margin: 30px 0;
  display: flex;
  justify-content: center;
  gap: 10px;
  flex-wrap: wrap;
}

.letter {
  display: inline-block;
  min-width: 40px;
  border-bottom: 2px solid black;
}

.hint-section {
  margin: 15px 0;
}

.hint-btn {
  background: #ffc107;
  padding: 5px;
  color: #333;
}

.hint-text {
  margin-top: 10px;
  padding: 10px;
  background: #fff3cd;
  border-radius: 8px;
  color: #856404;
}

.keyboard {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
  margin: 0 auto;
  max-width: 580px;
}

.keyboard button {
  width: 45px;
  height: 45px;
  font-size: 18px;
  cursor: pointer;
  background: #f0f0f0;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.keyboard button:disabled {
  background: #ddd;
  cursor: not-allowed;
}

.message {
  margin: 20px 0;
  padding: 20px;
  background: #f9f9f9;
  border-radius: 10px;
}

button {

  font-size: 16px;
  cursor: pointer;
  background: #42b983;
  color: gray;
  border: none;
  padding: 5px;
  border-radius: 5px;
}
p{
    margin: 7px 0;
}
</style>