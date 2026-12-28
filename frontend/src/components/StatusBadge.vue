<template>
  <span
    :class="[
      'inline-flex items-center whitespace-nowrap px-2.5 py-1 rounded-full text-xs font-semibold select-none border',
      styleMap[statusKey]?.classes || 'bg-slate-50 text-slate-600 border-slate-200'
    ]"
  >
    <!-- Dot indicator -->
    <span
      :class="[
        'w-1.5 h-1.5 rounded-full mr-1.5',
        styleMap[statusKey]?.dot || 'bg-slate-400'
      ]"
    ></span>
    {{ styleMap[statusKey]?.label || status }}
  </span>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  status: {
    type: String,
    required: true
  }
})

// Normalize status key (handles both string and Enum value if cast)
const statusKey = computed(() => {
  if (typeof props.status === 'object' && props.status !== null) {
    return props.status.value || String(props.status)
  }
  return String(props.status).toLowerCase()
})

const styleMap = {
  draft: {
    label: 'Draft',
    classes: 'bg-slate-50 text-slate-600 border-slate-200',
    dot: 'bg-slate-400'
  },
  submitted: {
    label: 'Diajukan',
    classes: 'bg-blue-50 text-blue-700 border-blue-200',
    dot: 'bg-blue-500'
  },
  under_review: {
    label: 'Sedang Ditinjau',
    classes: 'bg-amber-50 text-amber-700 border-amber-200',
    dot: 'bg-amber-500'
  },
  revision_requested: {
    label: 'Butuh Revisi',
    classes: 'bg-yellow-50 text-yellow-700 border-yellow-200',
    dot: 'bg-yellow-500'
  },
  approved: {
    label: 'Disetujui',
    classes: 'bg-emerald-50 text-emerald-700 border-emerald-200',
    dot: 'bg-emerald-500'
  },
  rejected: {
    label: 'Ditolak',
    classes: 'bg-rose-50 text-rose-700 border-rose-200',
    dot: 'bg-rose-500'
  }
}
</script>
