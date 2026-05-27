<template>
  <div class="min-h-screen bg-gray-100">
    <!-- Навигационная панель -->
    <nav class="bg-blue-600 text-white px-6 py-4 flex gap-6 shadow-md">
      <RouterLink
        to="/"
        class="hover:text-blue-200 transition-colors"
        active-class="font-bold underline"
      >
        Главная
      </RouterLink>
      <RouterLink
        to="/about"
        class="hover:text-blue-200 transition-colors"
        active-class="font-bold underline"
      >
        О нас
      </RouterLink>
      <RouterLink
        to="/contact"
        class="hover:text-blue-200 transition-colors"
        active-class="font-bold underline"
      >
        Контакты
      </RouterLink>
    </nav>

    <!-- Место отображения компонентов маршрута -->
    <main class="p-8">
      <RouterView />
    </main>
  </div>
</template>

<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>
