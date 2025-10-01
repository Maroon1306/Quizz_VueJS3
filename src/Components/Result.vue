<script setup>
defineProps({
  score: Number
})
defineEmits(["restart"])
</script>

<template>
  <div class="flex flex-col justify-center items-center text-center p-10">
    <h1 class="text-3xl font-bold mb-6">🎉 Félicitations !</h1>
    <p class="text-xl mb-6">Vous avez obtenu <span class="text-primary font-bold">{{ score }}/10</span></p>
    <button class="btn btn-secondary text-lg px-6 py-2" @click="$emit('restart')">
      Recommencer
    </button>
  </div>
</template>
