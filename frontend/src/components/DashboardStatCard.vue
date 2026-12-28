<template>
  <div
    :class="[
      'rounded-2xl border border-slate-200 bg-white p-5 shadow-sm transition-all hover:-translate-y-0.5 hover:shadow-md',
      colorStyles[color]?.cardHover || 'hover:border-indigo-200'
    ]"
  >
    <div class="mb-4 flex items-start justify-between gap-3">
      <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">{{ label }}</span>
      <div :class="['rounded-xl p-2', colorStyles[color]?.iconBox || 'bg-indigo-50 text-indigo-600']">
        <component :is="icon" v-if="typeof icon === 'object'" class="w-5 h-5" />
        <span v-else v-html="icon" class="w-5 h-5 block"></span>
      </div>
    </div>

    <div class="flex items-end justify-between">
      <h3 class="text-3xl font-extrabold tracking-tight text-slate-900">{{ value }}</h3>

      <!-- Optional Trend Badge -->
      <div
        v-if="trend"
        :class="[
          'flex items-center gap-1 text-xs font-semibold px-2 py-0.5 rounded-full',
          trend.type === 'up' ? 'bg-emerald-50 text-emerald-700' : 'bg-rose-50 text-rose-700'
        ]"
      >
        <svg v-if="trend.type === 'up'" class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />
        </svg>
        <svg v-else class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 17h8m0 0v-8m0 8l-8-8-4 4-6-6" />
        </svg>
        {{ trend.value }}
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  label: {
    type: String,
    required: true
  },
  value: {
    type: [String, Number],
    required: true
  },
  icon: {
    type: [Object, String],
    required: true
  },
  color: {
    type: String,
    default: 'purple',
    validator: (value) => ['purple', 'blue', 'amber', 'emerald', 'rose', 'gray'].includes(value)
  },
  trend: {
    type: Object,
    default: null,
    validator: (value) => ['up', 'down'].includes(value?.type)
  }
})

const colorStyles = {
  purple: {
    cardHover: 'hover:border-violet-200',
    iconBox: 'bg-violet-50 text-violet-600'
  },
  blue: {
    cardHover: 'hover:border-blue-200',
    iconBox: 'bg-blue-50 text-blue-600'
  },
  amber: {
    cardHover: 'hover:border-amber-200',
    iconBox: 'bg-amber-50 text-amber-600'
  },
  emerald: {
    cardHover: 'hover:border-emerald-200',
    iconBox: 'bg-emerald-50 text-emerald-600'
  },
  rose: {
    cardHover: 'hover:border-rose-200',
    iconBox: 'bg-rose-50 text-rose-600'
  },
  gray: {
    cardHover: 'hover:border-slate-300',
    iconBox: 'bg-slate-100 text-slate-600'
  }
}
</script>
