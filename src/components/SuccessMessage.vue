<script setup>
import ConfettiEffect from './ConfettiEffect.vue'
</script>

<template>
  <div class="flex flex-col items-center justify-center min-h-[60vh] space-y-8 relative px-4">
    <ConfettiEffect />
    
    <div class="celebration-container animate-mega-bounce">
      <h1 class="text-7xl md:text-9xl font-['Sacramento'] text-rose-600 drop-shadow-lg leading-tight">
        Yay! I love you! ❤️
      </h1>
      
      <div class="mt-8 space-y-4">
        <p class="text-3xl md:text-4xl text-rose-500 font-bold font-['Montserrat'] animate-pulse">
          It's a Date! ✨
        </p>
        <p class="text-xl md:text-2xl text-rose-400 font-light font-['Montserrat']">
          See you on February 14th, my Valentine! 🌹
        </p>
      </div>

      <div class="mt-12 relative group">
        <!-- Glow effect behind image -->
        <div class="absolute -inset-4 bg-rose-300 rounded-full blur-3xl opacity-30 group-hover:opacity-50 transition-opacity duration-500"></div>
        
        <img 
          src="https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExbnZ6Znd6Z3Z6Z3Z6Z3Z6Z3Z6Z3Z6Z3Z6Z3Z6Z3Z6Z3Z6JmVwPXYxX2ludGVybmFsX2dpZl9ieV9pZCZjdD1n/MDJ9IbxxvDUQM/giphy.gif" 
          alt="Happy cat celebration" 
          class="relative mx-auto rounded-3xl shadow-2xl w-72 md:w-96 transform hover:scale-105 transition-transform duration-500 border-8 border-white"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.animate-mega-bounce {
  animation: megaBounce 1.5s cubic-bezier(0.25, 0.46, 0.45, 0.94) both;
}

@keyframes megaBounce {
  0% { transform: scale(0); opacity: 0; }
  60% { transform: scale(1.1); opacity: 1; }
  80% { transform: scale(0.95); }
  100% { transform: scale(1); }
}

.drop-shadow-lg {
  filter: drop-shadow(0 4px 6px rgba(225, 29, 72, 0.2));
}
</style>