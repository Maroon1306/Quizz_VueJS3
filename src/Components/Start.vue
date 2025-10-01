<script setup>
defineEmits(["begin"])
</script>

<template>
  <div class="flex flex-col justify-center items-center text-center p-10">
    <h1 class="text-3xl font-bold mb-6">👋 Bonjour !</h1>
    <p class="text-xl mb-6">Êtes-vous prêt pour commencer le quiz ?</p>
    <button class="btn btn-primary text-lg px-6 py-2" @click="$emit('begin')">
      Commencer maintenant
    </button>
  </div>
</template>
