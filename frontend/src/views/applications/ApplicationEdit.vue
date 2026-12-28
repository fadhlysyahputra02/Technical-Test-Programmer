<template>
  <div class="space-y-6">
    <!-- Back Link -->
    <router-link to="/applications" class="inline-flex items-center gap-2 text-sm font-medium text-slate-500 transition-colors hover:text-indigo-700">
      <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
      </svg>
      Kembali ke Daftar Permohonan
    </router-link>

    <!-- Loading Details -->
    <div v-if="fetching" class="flex items-center justify-center py-20">
      <svg class="h-10 w-10 animate-spin text-indigo-600" fill="none" viewBox="0 0 24 24">
        <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
        <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
      </svg>
    </div>

    <div v-else class="space-y-6">
      <div class="flex flex-col justify-between gap-4 sm:flex-row sm:items-center">
        <div>
          <h1 class="text-3xl font-extrabold tracking-tight text-slate-900">
            Edit Permohonan
          </h1>
          <p class="mt-1 font-mono text-sm text-slate-500">Nomor: {{ application.application_number }} (Versi {{ application.version }})</p>
        </div>
        <StatusBadge :status="application.status" />
      </div>

      <div class="grid grid-cols-1 gap-6 lg:grid-cols-3">
        <!-- Main Form & File Uploader -->
        <div class="space-y-6 lg:col-span-2">
          <!-- Details Form Card -->
          <div class="rounded-3xl border border-slate-200 bg-white p-6 shadow-sm">
            <h3 class="mb-4 text-lg font-bold text-slate-900">Detail Pengajuan</h3>
            <div class="space-y-4">
              <div>
                <label class="mb-1.5 block text-sm font-semibold text-slate-700">Proyek Terkait</label>
                <p class="rounded-lg border border-slate-200 bg-slate-50 px-4 py-2.5 text-sm font-medium text-slate-800">
                  {{ application.project?.name || '–' }}
                </p>
              </div>

              <div>
                <label class="mb-1.5 block text-sm font-semibold text-slate-700">Catatan Permohonan</label>
                <textarea
                  v-model="notes"
                  placeholder="Masukkan penjelasan tambahan atau catatan untuk penilai..."
                  rows="4"
                  class="w-full rounded-lg border border-slate-300 bg-white px-4 py-2.5 text-sm text-slate-900 shadow-sm placeholder:text-slate-400 transition focus:border-indigo-500 focus:outline-none focus:ring-4 focus:ring-indigo-500/10"
                ></textarea>
              </div>
            </div>
          </div>

          <!-- File Upload Card -->
          <div class="space-y-4 rounded-3xl border border-slate-200 bg-white p-6 shadow-sm">
            <h3 class="text-lg font-bold text-slate-900">Unggah Dokumen Pendukung</h3>
            <p class="text-sm text-slate-500">Harap unggah dokumen yang diperlukan. Setidaknya dibutuhkan 1 dokumen sebelum mengajukan permohonan.</p>

            <FileUploader
              accept=".pdf,.doc,.docx,.jpg,.jpeg,.png"
              :maxSize="10"
              :multiple="true"
              :uploadUrl="`${apiBaseUrl}/api/applications/${applicationId}/documents`"
              @upload-complete="handleFileUpload"
            />
          </div>
        </div>

        <!-- Document List & Actions -->
        <div class="space-y-6">
          <!-- Uploaded Documents Card -->
          <div class="flex max-h-[450px] flex-col rounded-3xl border border-slate-200 bg-white p-6 shadow-sm">
            <h3 class="mb-4 text-lg font-bold text-slate-900">Dokumen Terlampir</h3>

            <div class="flex-grow space-y-3 overflow-y-auto pr-1">
              <div
                v-for="doc in application.documents"
                :key="doc.id"
                class="flex items-center justify-between gap-3 rounded-xl border border-slate-200 bg-slate-50 p-3"
              >
                <div class="overflow-hidden">
                  <p class="truncate text-xs font-semibold text-slate-800">{{ doc.file_name }}</p>
                  <p class="text-[11px] text-slate-500">{{ formatSize(doc.file_size) }}</p>
                </div>
                <button
                  class="shrink-0 p-1 text-rose-500 transition-colors hover:text-rose-700"
                  aria-label="Hapus dokumen"
                  @click="confirmDeleteDoc(doc)"
                >
                  <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                  </svg>
                </button>
              </div>

              <div v-if="!application.documents || application.documents.length === 0" class="py-8 text-center text-xs italic text-slate-500">
                Belum ada dokumen diunggah.
              </div>
            </div>
          </div>

          <!-- Form Submissions Actions -->
          <div class="space-y-3 rounded-3xl border border-slate-200 bg-white p-6 shadow-sm">
            <BaseButton
              variant="secondary"
              customClass="w-full justify-center"
              :loading="saving"
              @click="saveDraft"
            >
              Simpan Draft
            </BaseButton>

            <BaseButton
              variant="primary"
              customClass="w-full justify-center"
              :disabled="!application.documents || application.documents.length === 0"
              @click="showSubmitModal = true"
            >
              Submit Permohonan
            </BaseButton>
          </div>
        </div>
      </div>
    </div>

    <!-- Confirm Submit Modal -->
    <ConfirmModal
      :show="showSubmitModal"
      title="Submit Permohonan"
      message="Apakah Anda yakin ingin mengajukan permohonan ini? Setelah diajukan, permohonan tidak dapat diedit sampai mendapatkan penilaian."
      confirm-label="Ajukan Sekarang"
      variant="primary"
      @confirm="submitApplication"
      @cancel="showSubmitModal = false"
    />

    <!-- Confirm Delete Document Modal -->
    <ConfirmModal
      :show="showDeleteDocModal"
      title="Hapus Dokumen"
      :message="`Hapus dokumen '${docToDelete?.file_name}'?`"
      confirm-label="Hapus"
      variant="danger"
      @confirm="deleteDocument"
      @cancel="showDeleteDocModal = false"
    />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import api from '../../utils/api'
import { useToast } from '../../composables/useToast'
import StatusBadge from '../../components/StatusBadge.vue'
import BaseButton from '../../components/BaseButton.vue'
import ConfirmModal from '../../components/ConfirmModal.vue'
import FileUploader from '../../components/FileUploader.vue'

const apiBaseUrl = import.meta.env.VITE_API_URL || 'http://localhost:8000'

const router = useRouter()
const route = useRoute()
const { success, error: toastError } = useToast()

const fetching = ref(true)
const saving = ref(false)
const application = ref({})
const notes = ref('')

const applicationId = route.params.id

const showSubmitModal = ref(false)
const showDeleteDocModal = ref(false)
const docToDelete = ref(null)

const formatSize = (bytes) => {
  if (!bytes) return '–'
  if (bytes < 1024) return bytes + ' B'
  if (bytes < 1048576) return (bytes / 1024).toFixed(1) + ' KB'
  return (bytes / 1048576).toFixed(2) + ' MB'
}

const fetchApplicationDetails = async () => {
  try {
    const response = await api.get(`/api/applications/${applicationId}`)
    application.value = response.data.data
    notes.value = response.data.data.notes || ''
  } catch (err) {
    toastError('Gagal memuat detail permohonan.')
    router.push('/applications')
  } finally {
    fetching.value = false
  }
}

const saveDraft = async () => {
  saving.value = true
  try {
    await api.put(`/api/applications/${applicationId}`, { notes: notes.value })
    success('Draft permohonan berhasil disimpan.')
  } catch (err) {
    toastError('Gagal menyimpan draft permohonan.')
  } finally {
    saving.value = false
  }
}

const handleFileUpload = () => {
  // Called by FileUploader after each file is successfully uploaded to the server.
  // Refresh the document list so the newly uploaded file appears in "Dokumen Terlampir".
  success('Dokumen berhasil diunggah.')
  fetchApplicationDetails()
}

const confirmDeleteDoc = (doc) => {
  docToDelete.value = doc
  showDeleteDocModal.value = true
}

const deleteDocument = async () => {
  if (!docToDelete.value) return
  try {
    await api.delete(`/api/applications/${applicationId}/documents/${docToDelete.value.id}`)
    success('Dokumen berhasil dihapus.')
    showDeleteDocModal.value = false
    fetchApplicationDetails()
  } catch (err) {
    toastError('Gagal menghapus dokumen.')
  }
}

const submitApplication = async () => {
  showSubmitModal.value = false
  try {
    // Save draft notes first
    await api.put(`/api/applications/${applicationId}`, { notes: notes.value })

    // Submit application
    await api.post(`/api/applications/${applicationId}/submit`)
    success('Permohonan berhasil diajukan!')
    router.push('/applications')
  } catch (err) {
    toastError(err.response?.data?.message || 'Gagal mengajukan permohonan.')
  }
}

onMounted(() => {
  fetchApplicationDetails()
})
</script>
