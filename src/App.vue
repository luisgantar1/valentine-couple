<script setup>
import { ref } from 'vue'
import FloatingHearts from './components/FloatingHearts.vue'
import ValentineQuestion from './components/ValentineQuestion.vue'
import SuccessMessage from './components/SuccessMessage.vue'

const accepted = ref(false)
</script>

<template>
  <div class="min-h-screen bg-pink-100 flex flex-col items-center justify-center relative font-['Montserrat']">
    <FloatingHearts />

    <main class="z-10 px-4">
      <ValentineQuestion v-if="!accepted" @accepted="accepted = true" />
      <SuccessMessage v-else />
    </main>
  </div>
</template>

<style>
/* Global resets or fonts if needed */
body {
  margin: 0;
  overflow: hidden;
}
</style>
