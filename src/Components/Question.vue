<script setup>
defineProps({
  data: Object,
  selected: String
})
defineEmits(["update:selected"])
</script>

<template>
  <div class="flex flex-col justify-start p-5 m-6 ml-30">
    <div class="flex flex-row justify-start">
      <h1 class="text-lg">{{ data.question }}</h1>
    </div>
    <div class="flex flex-col mt-4 space-y-4 ml-12">
      <label v-for="(choice, index) in data.choices" :key="index">
        <input
          type="radio"
          name="reponse"
          class="radio radio-primary mr-2"
          :value="choice"
          :checked="choice === selected"
          @change="$emit('update:selected', choice)"
        />
        {{ choice }}
      </label>
    </div>
  </div>
</template>
