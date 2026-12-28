<template>
  <div class="mx-auto max-w-xl space-y-6">
    <!-- Back Link -->
    <router-link to="/projects" class="inline-flex items-center gap-2 text-sm font-medium text-slate-500 transition-colors hover:text-indigo-700">
      <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
      </svg>
      Kembali ke Daftar Proyek
    </router-link>

    <div>
      <h1 class="text-3xl font-extrabold tracking-tight text-slate-900">Buat Proyek Baru</h1>
      <p class="mt-1 text-sm text-slate-500">Tambahkan detail proyek baru untuk pengajuan permohonan Anda</p>
    </div>

    <div class="rounded-3xl border border-slate-200 bg-white p-6 shadow-sm sm:p-8">
      <form @submit.prevent="handleSubmit" class="space-y-5">
        <BaseInput
          label="Nama Proyek"
          v-model="form.name"
          required
          placeholder="Masukkan nama proyek Anda"
          :error="errors.name?.[0] || clientErrors.name"
        />

        <div class="flex flex-col">
          <label class="mb-1.5 block text-sm font-semibold text-slate-700">Deskripsi Proyek</label>
          <textarea
            v-model="form.description"
            placeholder="Jelaskan deskripsi proyek Anda..."
            rows="5"
            class="w-full rounded-lg border border-slate-300 bg-white px-4 py-2.5 text-sm text-slate-900 shadow-sm placeholder:text-slate-400 transition focus:border-indigo-500 focus:outline-none focus:ring-4 focus:ring-indigo-500/10"
          ></textarea>
        </div>

        <BaseSelect
          label="Status Awal"
          v-model="form.status"
          :options="statusOptions"
          :placeholder="null"
        />

        <div v-if="generalError" class="rounded-lg border border-rose-200 bg-rose-50 p-3 text-xs text-rose-700">
          {{ generalError }}
        </div>

        <div class="flex justify-end gap-3 pt-2">
          <router-link to="/projects">
            <BaseButton variant="ghost">Batal</BaseButton>
          </router-link>
          <BaseButton
            type="submit"
            :loading="loading"
          >
            Simpan Proyek
          </BaseButton>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import api from '../../utils/api'
import { useToast } from '../../composables/useToast'
import BaseInput from '../../components/BaseInput.vue'
import BaseSelect from '../../components/BaseSelect.vue'
import BaseButton from '../../components/BaseButton.vue'

const router = useRouter()
const { success, error: toastError } = useToast()

const loading = ref(false)
const form = ref({
  name: '',
  description: '',
  status: 'active'
})

const errors = ref({})
const clientErrors = ref({})
const generalError = ref(null)

const statusOptions = [
  { value: 'active', label: 'Aktif' },
  { value: 'inactive', label: 'Non-Aktif' }
]

const validate = () => {
  clientErrors.value = {}
  let isValid = true

  if (!form.value.name.trim()) {
    clientErrors.value.name = 'Nama proyek wajib diisi.'
    isValid = false
  }

  return isValid
}

const handleSubmit = async () => {
  if (!validate()) return

  loading.value = true
  errors.value = {}
  generalError.value = null

  try {
    await api.post('/api/projects', form.value)
    success('Proyek baru berhasil dibuat.')
    router.push('/projects')
  } catch (err) {
    if (err.response?.status === 422) {
      errors.value = err.response.data.errors || {}
    } else {
      generalError.value = err.response?.data?.message || 'Gagal menyimpan proyek.'
    }
  } finally {
    loading.value = false
  }
}
</script>
