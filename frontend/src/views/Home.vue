<template>
  <div class="flex min-h-screen flex-col justify-between bg-slate-50 text-slate-900 selection:bg-indigo-100 selection:text-indigo-900">
    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-slate-200 bg-white/90 px-6 py-4 backdrop-blur">
      <div class="mx-auto flex w-full max-w-7xl items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="flex h-10 w-10 items-center justify-center rounded-xl bg-gradient-to-br from-indigo-600 to-violet-600 shadow-md shadow-indigo-600/20">
            <span class="text-lg font-bold text-white">LS</span>
          </div>
          <span class="text-lg font-semibold tracking-tight text-slate-900">Sistem Persetujuan Dokumen</span>
        </div>
        <nav class="flex items-center gap-3">
          <router-link to="/login" class="rounded-lg border border-slate-300 bg-white px-5 py-2 text-sm font-semibold text-slate-700 shadow-sm transition-colors hover:bg-slate-50">
            Masuk
          </router-link>
          <router-link to="/dashboard" class="rounded-lg bg-gradient-to-r from-indigo-600 to-violet-600 px-5 py-2 text-sm font-semibold text-white shadow-md shadow-indigo-600/20 transition-all hover:from-indigo-500 hover:to-violet-500">
            Dashboard
          </router-link>
        </nav>
      </div>
    </header>

    <!-- Main Hero -->
    <main class="relative flex flex-grow items-center justify-center overflow-hidden px-6 py-12">
      <!-- Dekorasi latar lembut -->
      <div class="pointer-events-none absolute -top-24 left-1/4 h-96 w-96 rounded-full bg-indigo-200/40 blur-3xl"></div>
      <div class="pointer-events-none absolute -bottom-24 right-1/4 h-96 w-96 rounded-full bg-violet-200/40 blur-3xl"></div>

      <div class="relative z-10 w-full max-w-4xl text-center">
        <div class="mb-6 inline-flex items-center gap-2 rounded-full border border-indigo-200 bg-indigo-50 px-3 py-1.5 text-xs font-semibold text-indigo-700">
          <span>Sistem Persetujuan Dokumen</span>
        </div>

        <h1 class="mb-6 text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl">
          Laravel 13 + Vue 3 <br class="hidden sm:inline" />
          <span class="bg-gradient-to-r from-indigo-600 to-violet-600 bg-clip-text text-transparent">Docker Stack</span>
        </h1>

        <p class="mx-auto mb-10 max-w-xl text-lg leading-relaxed text-slate-500">
          Aplikasi pengajuan dan persetujuan dokumen dengan PostgreSQL, Sanctum Auth, Pinia, Tailwind CSS v4, dan Spatie Permissions.
        </p>

        <!-- Tech Stack Cards Grid -->
        <div class="mx-auto grid max-w-3xl grid-cols-2 gap-4 text-left sm:grid-cols-4">
          <!-- Backend Card -->
          <div class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm transition-all hover:-translate-y-0.5 hover:shadow-md">
            <div class="mb-2 font-bold text-rose-600">Backend</div>
            <div class="font-semibold text-slate-900">Laravel 13</div>
            <div class="mt-1 text-xs text-slate-500">PHP 8.3 &amp; Sanctum</div>
          </div>
          <!-- Frontend Card -->
          <div class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm transition-all hover:-translate-y-0.5 hover:shadow-md">
            <div class="mb-2 font-bold text-emerald-600">Frontend</div>
            <div class="font-semibold text-slate-900">Vue 3</div>
            <div class="mt-1 text-xs text-slate-500">Vite, Router &amp; Pinia</div>
          </div>
          <!-- Database Card -->
          <div class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm transition-all hover:-translate-y-0.5 hover:shadow-md">
            <div class="mb-2 font-bold text-blue-600">Database</div>
            <div class="font-semibold text-slate-900">PostgreSQL</div>
            <div class="mt-1 text-xs text-slate-500">Persistent volume</div>
          </div>
          <!-- Styling Card -->
          <div class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm transition-all hover:-translate-y-0.5 hover:shadow-md">
            <div class="mb-2 font-bold text-cyan-600">Styling</div>
            <div class="font-semibold text-slate-900">Tailwind CSS</div>
            <div class="mt-1 text-xs text-slate-500">Version 4 (Vite)</div>
          </div>
        </div>
      </div>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-200 bg-white px-6 py-6 text-center text-xs text-slate-500">
      <p>&copy; 2026 LionStyle Technical Test. Built with Vue 3 &amp; Laravel 13.</p>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'Home'
}
</script>
