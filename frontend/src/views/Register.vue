<template>
  <div class="relative flex min-h-screen flex-col items-center justify-center overflow-hidden bg-gradient-to-br from-slate-50 via-white to-indigo-50 px-6 py-12 text-slate-900">
    <!-- Dekorasi latar lembut -->
    <div class="pointer-events-none absolute -top-32 right-0 h-96 w-96 rounded-full bg-indigo-200/40 blur-3xl"></div>
    <div class="pointer-events-none absolute -bottom-32 left-0 h-96 w-96 rounded-full bg-violet-200/40 blur-3xl"></div>

    <!-- Register Card -->
    <div class="relative z-10 w-full max-w-md rounded-3xl border border-slate-200 bg-white p-8 shadow-xl shadow-slate-200/70">
      <div class="mb-8 text-center">
        <div class="mx-auto mb-4 flex h-12 w-12 items-center justify-center rounded-2xl bg-gradient-to-br from-indigo-600 to-violet-600 shadow-lg shadow-indigo-600/25">
          <span class="text-xl font-bold text-white">LS</span>
        </div>
        <h2 class="text-3xl font-extrabold tracking-tight text-slate-900">
          Registrasi Akun
        </h2>
        <p class="mt-2 text-sm text-slate-500">Daftar sebagai pemohon (applicant)</p>
      </div>

      <form @submit.prevent="handleSubmit" class="space-y-5">
        <BaseInput
          label="Nama Lengkap"
          v-model="form.name"
          type="text"
          required
          placeholder="Masukkan nama lengkap Anda"
          :error="errors.name?.[0]"
        />

        <BaseInput
          label="Alamat Email"
          v-model="form.email"
          type="email"
          required
          placeholder="nama@email.com"
          :error="errors.email?.[0]"
        />

        <BaseInput
          label="Password"
          v-model="form.password"
          type="password"
          required
          placeholder="Minimal 8 karakter"
          :error="errors.password?.[0]"
        />

        <BaseInput
          label="Konfirmasi Password"
          v-model="form.password_confirmation"
          type="password"
          required
          placeholder="Ulangi password"
          :error="errors.password_confirmation?.[0]"
        />

        <div v-if="generalError" class="rounded-lg border border-rose-200 bg-rose-50 p-3 text-xs text-rose-700">
          {{ generalError }}
        </div>

        <BaseButton
          type="submit"
          :loading="loading"
          customClass="w-full py-3"
        >
          Daftar Sekarang
        </BaseButton>
      </form>

      <div class="mt-6 text-center text-sm text-slate-500">
        Sudah memiliki akun?
        <router-link to="/login" class="font-semibold text-indigo-600 hover:text-indigo-700 hover:underline">Masuk</router-link>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useAuth } from '../composables/useAuth'
import { useToast } from '../composables/useToast'
import BaseInput from '../components/BaseInput.vue'
import BaseButton from '../components/BaseButton.vue'

const router = useRouter()
const { register, loading } = useAuth()
const { success } = useToast()

const form = ref({
  name: '',
  email: '',
  password: '',
  password_confirmation: ''
})

const errors = ref({})
const generalError = ref(null)

const handleSubmit = async () => {
  errors.value = {}
  generalError.value = null

  try {
    await register(form.value)
    success('Registrasi berhasil! Selamat datang.')
    router.push('/dashboard')
  } catch (err) {
    if (err.response?.status === 422) {
      errors.value = err.response.data.errors || {}
    } else {
      generalError.value = err.response?.data?.message || 'Registrasi gagal.'
    }
  }
}
</script>
