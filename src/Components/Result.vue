<script setup>
defineProps({
  score: Number,
  results: Array
})
defineEmits(["restart"])
</script>

<template>
  <div class="flex flex-col justify-center items-center text-center p-10">
    <h1 class="text-3xl font-bold mb-6">🎉 Félicitations !</h1>
    <p class="text-xl mb-6">
      Vous avez obtenu 
      <span class="text-primary font-bold">{{ score }}/10</span>
    </p>

    <!-- 🔥 Ajout : Correction détaillée -->
    <div class="w-full max-w-3xl mt-6 text-left space-y-6">
      <div v-for="(res, index) in results" :key="index" class="p-4 rounded-lg border">
        <h2 class="font-bold text-lg mb-2">Q{{ index + 1 }}. {{ res.question }}</h2>

        <div v-if="res.isCorrect" class="text-green-600 font-semibold">
          ✅ Votre réponse : {{ res.userAnswer }}
        </div>

        <div v-else>
          <p class="text-red-600 font-semibold">❌ Mauvaise réponse : {{ res.userAnswer || "Aucune" }}</p>
          <p class="text-yellow-600 font-semibold">👉 Correction : {{ res.correctAnswer }}</p>
        </div>
      </div>
    </div>

    <!-- Bouton recommencer -->
    <button class="btn btn-secondary text-lg px-6 py-2 mt-8" @click="$emit('restart')">
      Recommencer
    </button>
  </div>
</template>
