<script setup>
import { Check, ClockFading, RotateCcw } from 'lucide-vue-next';

defineProps({
    progress: Number,
    current: Number,
    total: Number,
    timeLeft: Number,
    isLast: Boolean
})
defineEmits(["reset", "finish"])
</script>

<template>
    <div class="flex flex-row space-x-2 items-center lg:mx-8">
        <div class="mr-7">
            <h1 class="lg:text-xl font-bold">Passez toutes les Questions</h1>
        </div>

        <!-- Progression -->
        <div class="mr-4 lg:mr-6 flex flex-row items-center">
            <progress class="progress progress-primary h-3 w-36 lg:w-160 mr-4" :value="progress" max="100"></progress>
            <span class="text-xl font-bold">{{ current }}/{{ total }}</span>
        </div>

        <!-- Timer -->
        <div class="flex flex-row items-center space-x-4 mr-6">
            <div class="flex flex-row justify-center items-center">
                <ClockFading class="w-5 h-5 mr-2" />
                <span class="text-xl font-bold">{{ timeLeft }}s</span>
            </div>

            <div class="flex flex-row space-x-2">
                <!-- Reset -->
                <button class="btn btn-sm lg:btn-md btn-secondary" @click="$emit('reset')">
                    <RotateCcw class="w-5 h-5" /> Re-essayer
                </button>

                <!-- Terminer -->
                <button class="btn btn-sm lg:btn-md btn-primary" :disabled="!isLast" @click="$emit('finish')">
                    <Check class="w-5 h-5" /> Terminer
                </button>
            </div>
        </div>
    </div>
</template>
