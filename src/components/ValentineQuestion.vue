<script setup>
import { ref } from 'vue'

const emit = defineEmits(['accepted'])

const noButtonStyle = ref({})
const messageIndex = ref(0)
const currentMessage = ref("No")

const messages = [
  "Are you sure? 🥺",
  "Think again! ✨",
  "Pwease? 🌸",
  "I'll be very sad... 😭",
  "You're breaking my heart! 💔",
  "I'm gonna cry... 💧",
  "Really really sure? 🤨",
  "Don't do this to me! 🌹",
  "I'll give you chocolate! 🍫",
  "Last chance... 🥺",
]

const handleNoHover = () => {
  const x = Math.random() * (window.innerWidth - 150)
  const y = Math.random() * (window.innerHeight - 100)
  
  noButtonStyle.value = {
    position: 'fixed',
    left: `${x}px`,
    top: `${y}px`,
    transition: 'all 0.2s ease',
    zIndex: 50
  }
  
  if (messageIndex.value < messages.length) {
    currentMessage.value = messages[messageIndex.value]
    messageIndex.value++
  } else {
    currentMessage.value = "Just say Yes! 😤"
  }
}
</script>

<template>
  <div class="space-y-8 animate-fade-in text-center flex flex-col items-center">
    <h1 class="text-6xl md:text-8xl font-['Sacramento'] text-rose-600 mb-8">
      Will you be my Valentine?
    </h1>
    
    <div class="flex flex-wrap items-center justify-center gap-6 min-h-[100px]">
      <button 
        @click="emit('accepted')"
        class="px-8 py-4 bg-rose-500 hover:bg-rose-600 text-white rounded-full text-2xl font-bold shadow-lg transform hover:scale-110 transition-all duration-300 z-20"
      >
        Yes! ❤️
      </button>
      
      <button 
        :style="noButtonStyle"
        @mouseover="handleNoHover"
        @touchstart.prevent="handleNoHover"
        class="px-8 py-4 bg-gray-400 text-white rounded-full text-2xl font-bold shadow-lg transition-colors"
      >
        {{ currentMessage }}
      </button>
    </div>
    
    <div class="mt-12">
      <img 
        src="https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExM3Zic3VqM3Z6Z3Z6Z3Z6Z3Z6Z3Z6Z3Z6Z3Z6Z3Z6Z3Z6JmVwPXYxX2ludGVybmFsX2dpZl9ieV9pZCZjdD1n/KztT2c4u8mYYUiMKdJ/giphy.gif" 
        alt="Cute cat asking" 
        class="mx-auto rounded-lg shadow-md w-64 md:w-80"
      />
    </div>
  </div>
</template>

<style scoped>
.animate-fade-in {
  animation: fadeIn 1.5s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

button {
  cursor: pointer;
  user-select: none;
}
</style>