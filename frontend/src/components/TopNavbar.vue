<template>
  <header class="sticky top-0 z-50 border-b border-slate-200 bg-white/90 shadow-[0_1px_12px_rgba(15,23,42,0.04)] backdrop-blur">
    <div class="mx-auto flex h-16 w-full max-w-7xl items-center justify-between gap-4 px-4 sm:px-6 lg:px-8">
      <!-- Brand -->
      <router-link to="/dashboard" class="flex min-w-0 items-center gap-3" @click="mobileOpen = false">
        <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-gradient-to-br from-indigo-600 to-violet-600 text-base font-bold text-white shadow-md shadow-indigo-600/20">
          LS
        </span>
        <span class="min-w-0 leading-tight">
          <span class="block truncate text-[15px] font-bold tracking-tight text-slate-900">
            Sistem Persetujuan Dokumen
          </span>
          <span class="hidden text-xs text-slate-500 sm:block">Pengajuan &amp; persetujuan dokumen</span>
        </span>
      </router-link>

      <!-- Desktop navigation -->
      <nav class="hidden items-center gap-1 rounded-full border border-slate-200 bg-slate-50 p-1 md:flex" aria-label="Navigasi utama">
        <router-link
          v-for="item in navItems"
          :key="item.to"
          :to="item.to"
          :aria-current="isActive(item) ? 'page' : undefined"
          :class="[
            'inline-flex items-center gap-2 rounded-full px-4 py-2 text-sm font-semibold transition-colors',
            isActive(item)
              ? 'bg-white text-indigo-700 shadow-sm ring-1 ring-slate-200'
              : 'text-slate-600 hover:bg-white hover:text-slate-900'
          ]"
        >
          <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" :d="item.icon" />
          </svg>
          {{ item.label }}
        </router-link>
      </nav>

      <!-- User + logout (desktop) -->
      <div class="hidden items-center gap-3 md:flex">
        <div class="flex items-center gap-2.5">
          <span class="flex h-9 w-9 items-center justify-center rounded-full bg-indigo-100 text-sm font-bold text-indigo-700">
            {{ initial }}
          </span>
          <span class="hidden leading-tight lg:block">
            <span class="block max-w-[160px] truncate text-sm font-semibold text-slate-800">{{ authStore.user?.name || authStore.user?.email }}</span>
            <span class="block text-xs text-slate-500">{{ roleLabel }}</span>
          </span>
        </div>
        <button
          type="button"
          :disabled="authStore.loading"
          class="inline-flex items-center gap-1.5 rounded-lg border border-slate-300 bg-white px-3.5 py-2 text-sm font-semibold text-slate-700 shadow-sm transition-colors hover:border-rose-200 hover:bg-rose-50 hover:text-rose-700 disabled:pointer-events-none disabled:opacity-50"
          @click="handleLogout"
        >
          <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1" />
          </svg>
          Keluar
        </button>
      </div>

      <!-- Mobile menu button -->
      <button
        type="button"
        class="inline-flex h-10 w-10 items-center justify-center rounded-lg border border-slate-300 bg-white text-slate-700 shadow-sm md:hidden"
        :aria-expanded="mobileOpen"
        aria-label="Buka menu navigasi"
        @click="mobileOpen = !mobileOpen"
      >
        <svg v-if="!mobileOpen" class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
        <svg v-else class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Mobile navigation -->
    <div v-if="mobileOpen" class="border-t border-slate-200 bg-white px-4 pb-4 pt-3 md:hidden">
      <nav class="space-y-1" aria-label="Navigasi utama">
        <router-link
          v-for="item in navItems"
          :key="item.to"
          :to="item.to"
          :aria-current="isActive(item) ? 'page' : undefined"
          :class="[
            'flex items-center gap-3 rounded-xl px-4 py-3 text-sm font-semibold transition-colors',
            isActive(item) ? 'bg-indigo-50 text-indigo-700' : 'text-slate-600 hover:bg-slate-50 hover:text-slate-900'
          ]"
          @click="mobileOpen = false"
        >
          <svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" :d="item.icon" />
          </svg>
          {{ item.label }}
        </router-link>
      </nav>

      <div class="mt-3 flex items-center justify-between gap-3 border-t border-slate-100 px-1 pt-4">
        <div class="flex min-w-0 items-center gap-2.5">
          <span class="flex h-9 w-9 shrink-0 items-center justify-center rounded-full bg-indigo-100 text-sm font-bold text-indigo-700">
            {{ initial }}
          </span>
          <span class="min-w-0 leading-tight">
            <span class="block truncate text-sm font-semibold text-slate-800">{{ authStore.user?.name || authStore.user?.email }}</span>
            <span class="block truncate text-xs text-slate-500">{{ roleLabel }} &bull; {{ authStore.user?.email }}</span>
          </span>
        </div>
        <button
          type="button"
          :disabled="authStore.loading"
          class="shrink-0 rounded-lg border border-slate-300 bg-white px-3.5 py-2 text-sm font-semibold text-slate-700 shadow-sm transition-colors hover:border-rose-200 hover:bg-rose-50 hover:text-rose-700 disabled:pointer-events-none disabled:opacity-50"
          @click="handleLogout"
        >
          Keluar
        </button>
      </div>
    </div>
  </header>
</template>

<script setup>
import { computed, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useAuthStore } from '../stores/auth'

const authStore = useAuthStore()
const route = useRoute()
const router = useRouter()
const mobileOpen = ref(false)

// Menu selalu sama di semua halaman terautentikasi, menyesuaikan role pengguna.
const navItems = computed(() => {
  const dashboard = {
    label: 'Dashboard',
    to: '/dashboard',
    match: (path) => path === '/dashboard',
    icon: 'M4 5a1 1 0 011-1h4a1 1 0 011 1v5a1 1 0 01-1 1H5a1 1 0 01-1-1V5zm10 0a1 1 0 011-1h4a1 1 0 011 1v3a1 1 0 01-1 1h-4a1 1 0 01-1-1V5zM4 15a1 1 0 011-1h4a1 1 0 011 1v4a1 1 0 01-1 1H5a1 1 0 01-1-1v-4zm10-1a1 1 0 011-1h4a1 1 0 011 1v4a1 1 0 01-1 1h-4a1 1 0 01-1-1v-4z'
  }

  if (authStore.role === 'reviewer') {
    return [
      dashboard,
      {
        label: 'Persetujuan Masuk',
        to: '/reviewer/applications',
        match: (path) => path.startsWith('/reviewer'),
        icon: 'M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z'
      }
    ]
  }

  return [
    dashboard,
    {
      label: 'Proyek',
      to: '/projects',
      match: (path) => path.startsWith('/projects'),
      icon: 'M3 7v10a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2h-6l-2-2H5a2 2 0 00-2 2z'
    },
    {
      label: 'Permohonan',
      to: '/applications',
      match: (path) => path.startsWith('/applications'),
      icon: 'M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2'
    }
  ]
})

const isActive = (item) => item.match(route.path)

const initial = computed(() => {
  const name = authStore.user?.name || authStore.user?.email || 'U'
  return name.charAt(0).toUpperCase()
})

const roleLabel = computed(() => {
  if (authStore.role === 'reviewer') return 'Penilai (Reviewer)'
  if (authStore.role === 'applicant') return 'Pemohon (Applicant)'
  return 'Pengguna'
})

watch(
  () => route.path,
  () => {
    mobileOpen.value = false
  }
)

const handleLogout = async () => {
  mobileOpen.value = false
  await authStore.logout()
  router.push('/login')
}
</script>
