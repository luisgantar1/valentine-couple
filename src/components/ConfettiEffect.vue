<script setup>
import { ref, onMounted } from 'vue'

const particles = ref([])

const colors = ['#ff0054', '#ff4d6d', '#ff758f', '#ff8fa3', '#ffb3c1', '#fb6f92']
const shapes = ['❤️', '💖', '💝', '💕', '✨', '🌸']

onMounted(() => {
  const newParticles = []
  for (let i = 0; i < 80; i++) {
    const angle = Math.random() * Math.PI * 2
    const velocity = 50 + Math.random() * 50
    newParticles.push({
      id: i,
      shape: shapes[Math.floor(Math.random() * shapes.length)],
      color: colors[Math.floor(Math.random() * colors.length)],
      size: (15 + Math.random() * 15) + 'px',
      // Random direction
      x: Math.cos(angle) * velocity + 'vw',
      y: Math.sin(angle) * velocity + 'vh',
      rotation: Math.random() * 360 + 'deg',
      delay: (Math.random() * 0.5) + 's'
    })
  }
  particles.value = newParticles
})
</script>

<template>
  <div class="fixed inset-0 pointer-events-none z-50 overflow-hidden flex items-center justify-center">
    <div 
      v-for="p in particles" 
      :key="p.id"
      class="particle"
      :style="{
        '--target-x': p.x,
        '--target-y': p.y,
        '--target-rot': p.rotation,
        color: p.color,
        fontSize: p.size,
        animationDelay: p.delay
      }"
    >
      {{ p.shape }}
    </div>
  </div>
</template>

<style scoped>
.particle {
  position: absolute;
  opacity: 0;
  user-select: none;
  will-change: transform, opacity;
  transform: translate3d(0, 0, 0);
  animation: burst 2.5s cubic-bezier(0.1, 0.8, 0.3, 1) forwards;
}

@keyframes burst {
  0% {
    opacity: 1;
    transform: translate3d(0, 0, 0) scale(0) rotate(0deg);
  }
  15% {
    opacity: 1;
    transform: translate3d(0, 0, 0) scale(1.2) rotate(20deg);
  }
  100% {
    opacity: 0;
    transform: translate3d(var(--target-x), var(--target-y), 0) scale(0.5) rotate(var(--target-rot));
  }
}
</style>