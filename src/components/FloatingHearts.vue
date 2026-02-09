<script setup>
import { ref, onMounted } from 'vue'

const hearts = ref([])

onMounted(() => {
  for (let i = 0; i < 20; i++) {
    hearts.value.push({
      id: i,
      left: Math.random() * 100 + '%',
      size: Math.random() * 20 + 10 + 'px',
      duration: Math.random() * 5 + 5 + 's',
      delay: Math.random() * 5 + 's'
    })
  }
})
</script>

<template>
  <div class="absolute inset-0 pointer-events-none overflow-hidden">
    <div 
      v-for="heart in hearts" 
      :key="heart.id"
      class="heart-bg"
      :style="{
        left: heart.left,
        width: heart.size,
        height: heart.size,
        animationDuration: heart.duration,
        animationDelay: heart.delay
      }"
    >
      ❤️
    </div>
  </div>
</template>

<style scoped>
@keyframes float {
  0% { transform: translateY(110vh) rotate(0deg); opacity: 1; }
  100% { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
}

.heart-bg {
  position: absolute;
  bottom: -50px;
  animation: float linear infinite;
  font-size: 2rem;
  z-index: 0;
}
</style>
