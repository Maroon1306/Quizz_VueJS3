<script setup lang="ts">
import { ref } from "vue"
import Start from "./Components/Start.vue"
import Quiz from "./Components/Quiz.vue"
import Result from "./Components/Result.vue"
import quizz from "../assets/quizz.json"

const page = ref<"start" | "quiz" | "result">("start")
const score = ref(0)
let selectedQuestions = ref([])

// Fonction pour lancer le quiz
function startQuiz() {
  // Mélanger les questions et prendre 10
  selectedQuestions.value = [...quizz]
    .sort(() => Math.random() - 0.5)
    .slice(0, 10)
  score.value = 0
  page.value = "quiz"
}

// Quand le quiz est fini
function finishQuiz(finalScore: number) {
  score.value = finalScore
  page.value = "result"
}

// Recommencer depuis zéro
function restart() {
  page.value = "start"
}
</script>

<template>
  <div class="container p-12 mt-50 lg:mt-20">
    <div class="bg-base-300 rounded-3xl p-5  md:p-8 flex flex-col gap-4 lg:w-full">
      <Start v-if="page === 'start'" @begin="startQuiz" />
      <Quiz
        v-if="page === 'quiz'"
        :questions="selectedQuestions"
        @finished="finishQuiz"
      />
      <Result v-if="page === 'result'" :score="score" @restart="restart" />
    </div>
  </div>
</template>
