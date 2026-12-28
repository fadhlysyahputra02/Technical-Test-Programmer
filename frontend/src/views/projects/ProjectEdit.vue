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
      <h1 class="text-3xl font-extrabold tracking-tight text-slate-900">Edit Proyek</h1>
      <p class="mt-1 text-sm text-slate-500">Ubah detail proyek pengajuan permohonan Anda</p>
    </div>

    <div class="rounded-3xl border border-slate-200 bg-white p-6 shadow-sm sm:p-8">
      <div v-if="fetching" class="flex items-center justify-center py-12">
        <svg class="h-8 w-8 animate-spin text-indigo-600" fill="none" viewBox="0 0 24 24">
          <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
          <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
        </svg>
      </div>

      <form v-else @submit.prevent="handleSubmit" class="space-y-5">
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
          label="Status Proyek"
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
            Perbarui Proyek
          </BaseButton>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import api from '../../utils/api'
import { useToast } from '../../composables/useToast'
import BaseInput from '../../components/BaseInput.vue'
import BaseSelect from '../../components/BaseSelect.vue'
import BaseButton from '../../components/BaseButton.vue'

const router = useRouter()
const route = useRoute()
const { success, error: toastError } = useToast()

const fetching = ref(true)
const loading = ref(false)
const projectId = route.params.id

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

const fetchProjectDetails = async () => {
  try {
    const response = await api.get(`/api/projects/${projectId}`)
    const project = response.data.data
    form.value = {
      name: project.name || '',
      description: project.description || '',
      status: project.status || 'active'
    }
  } catch (err) {
    toastError('Gagal memuat detail proyek.')
    router.push('/projects')
  } finally {
    fetching.value = false
  }
}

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
    await api.put(`/api/projects/${projectId}`, form.value)
    success('Proyek berhasil diperbarui.')
    router.push('/projects')
  } catch (err) {
    if (err.response?.status === 422) {
      errors.value = err.response.data.errors || {}
    } else {
      generalError.value = err.response?.data?.message || 'Gagal memperbarui proyek.'
    }
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchProjectDetails()
})
</script>
