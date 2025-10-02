<script setup lang="ts">
import { ref, computed, onMounted } from "vue"
import Boutton from "./Boutton.vue"
import Entete from "./Entete.vue"
import Question from "./Question.vue"

const props = defineProps({
  questions: { type: Array, required: true }
})
const emit = defineEmits(["finished"])

// État
const currentIndex = ref(0)
const total = props.questions.length
const selectedAnswer = ref<string | null>(null)
const answers = ref<(string | null)[]>(Array(total).fill(null))
const score = ref(0)

// Progression
const progress = computed(() => ((currentIndex.value + 1) / total) * 100)

// Timer
const timeLeft = ref(60)
let interval: NodeJS.Timer | null = null

function resetTimer() {
  timeLeft.value = 60
  if (interval) clearInterval(interval)
  interval = setInterval(() => {
    if (timeLeft.value > 0) {
      timeLeft.value--
    } else {
      console.log("time out")
      nextQuestion()
    }
  }, 1000)
}

// Navigation
function nextQuestion() {
  if (selectedAnswer.value !== null) {
    answers.value[currentIndex.value] = selectedAnswer.value
  }
  if (currentIndex.value < total - 1) {
    currentIndex.value++
    selectedAnswer.value = answers.value[currentIndex.value]
    resetTimer()
  }
}

function prevQuestion() {
  if (currentIndex.value > 0) {
    currentIndex.value--
    selectedAnswer.value = answers.value[currentIndex.value]
    resetTimer()
  }
}

// Terminer → 🔥 CHANGÉ
function finishQuiz() {
  score.value = 0
  const results: any[] = []

  props.questions.forEach((q: any, index: number) => {
    const userAnswer = answers.value[index]
    const isCorrect = userAnswer === q.answer
    if (isCorrect) score.value++

    results.push({
      question: q.question,
      choices: q.choices,
      correctAnswer: q.answer,
      userAnswer,
      isCorrect
    })
  })

  if (interval) clearInterval(interval)
  emit("finished", { score: score.value, results })
}

// Reset complet (quand on clique "Re-essayer")
function resetQuiz() {
  currentIndex.value = 0
  score.value = 0
  answers.value = Array(total).fill(null)
  selectedAnswer.value = null
  resetTimer()
  console.log("Quiz réinitialisé")
}

// Initialisation
onMounted(() => {
  resetTimer()
})
</script>


<template>
  <div class="flex flex-col">
    <Entete class="mb-4"
      :progress="progress"
      :current="currentIndex + 1"
      :total="total"
      :timeLeft="timeLeft"
      :isLast="currentIndex === total - 1"
      @reset="resetQuiz"
      @finish="finishQuiz"
    />

    <hr class="ml-8 w-143 lg:w-332 text-bold text-primary text-3xl" height="80px" />

    <Question
      :data="props.questions[currentIndex]"
      v-model:selected="selectedAnswer"
    />

    <Boutton
      @next="nextQuestion"
      @prev="prevQuestion"
      :isFirst="currentIndex === 0"
      :isLast="currentIndex === total - 1"
    />
  </div>
</template>
