<template>
  <div class="flex items-center justify-center px-6 py-16">
    <div class="w-full max-w-md rounded-3xl border border-slate-200 bg-white px-8 py-12 text-center shadow-sm">
      <h1 class="mb-2 select-none text-8xl font-black text-rose-100">403</h1>
      <h2 class="mb-2 text-2xl font-bold text-slate-900">Akses Ditolak</h2>
      <p class="mb-8 text-sm text-slate-500">Anda tidak memiliki izin (role/permission) untuk mengakses halaman ini.</p>

      <router-link
        to="/dashboard"
        class="inline-block rounded-lg bg-gradient-to-r from-indigo-600 to-violet-600 px-6 py-3 text-sm font-semibold text-white shadow-md shadow-indigo-600/20 transition-all hover:from-indigo-500 hover:to-violet-500"
      >
        Kembali ke Dashboard
      </router-link>
    </div>
  </div>
</template>

<script setup>
// Static 403 Page
</script>
