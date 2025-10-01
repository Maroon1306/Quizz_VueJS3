<script setup>
import { ArrowLeft, ArrowRight } from 'lucide-vue-next'

defineProps({
  isFirst: Boolean,
  isLast: Boolean
})
defineEmits(["next", "prev"])
</script>

<template>
  <div class="flex flex-row justify-center items-center">
    <div class="mr-4">
      <button
        class="btn btn-secondary"
        :disabled="isFirst"
        @click="$emit('prev')"
      >
        <ArrowLeft /> Précédent
      </button>
    </div>
    <div>
      <button
        class="btn btn-primary"
        :disabled="isLast"
        @click="$emit('next')"
      >
        Suivant <ArrowRight />
      </button>
    </div>
  </div>
</template>
