<template>
  <!-- Halaman terautentikasi: top navbar yang sama selalu tampil di atas -->
  <div v-if="showNavbar" class="flex min-h-screen flex-col bg-slate-50 text-slate-900">
    <TopNavbar />

    <main class="mx-auto w-full max-w-7xl flex-1 px-4 py-6 sm:px-6 sm:py-8 lg:px-8">
      <router-view />
    </main>

    <footer class="border-t border-slate-200 bg-white">
      <div class="mx-auto flex w-full max-w-7xl flex-col items-center justify-between gap-2 px-4 py-5 text-center text-xs text-slate-500 sm:flex-row sm:px-6 sm:text-left lg:px-8">
        <p>&copy; 2026 LionStyle Technical Test. Sistem Persetujuan Dokumen.</p>
        <p>Vue 3 &bull; Laravel 13 &bull; PostgreSQL</p>
      </div>
    </footer>
  </div>

  <!-- Halaman tamu (login/register): tanpa navbar -->
  <router-view v-else />
</template>

<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { useAuthStore } from './stores/auth'
import TopNavbar from './components/TopNavbar.vue'

const route = useRoute()
const authStore = useAuthStore()

const showNavbar = computed(() => authStore.isAuthenticated && !route.meta.guest)
</script>
