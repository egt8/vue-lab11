<template>
  <div class="max-w-2xl mx-auto text-center">
    <h1 class="text-6xl font-bold text-red-500 mb-4">404</h1>
    <p class="text-gray-700 text-xl mb-6">Страница не найдена</p>
    <RouterLink to="/" class="text-blue-600 underline hover:text-blue-800">
      Вернуться на главную
    </RouterLink>
  </div>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>
