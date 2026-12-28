<template>
  <div class="flex flex-col w-full">
    <label
      v-if="label"
      class="block text-sm font-semibold text-slate-700 mb-1.5"
    >
      {{ label }}
      <span v-if="required" class="text-rose-500">*</span>
    </label>
    <div class="relative">
      <select
        :value="modelValue"
        :disabled="disabled"
        :class="[
          'w-full bg-white border rounded-lg px-4 py-2.5 pr-10 text-sm text-slate-900 shadow-sm focus:outline-none focus:ring-4 transition appearance-none cursor-pointer disabled:opacity-50 disabled:pointer-events-none',
          error
            ? 'border-rose-400 focus:border-rose-500 focus:ring-rose-500/10'
            : 'border-slate-300 focus:border-indigo-500 focus:ring-indigo-500/10'
        ]"
        @change="$emit('update:modelValue', $event.target.value)"
      >
        <!-- Placeholder tetap bisa dipilih lagi, misalnya untuk mengosongkan filter -->
        <option v-if="placeholder" value="">{{ placeholder }}</option>
        <option
          v-for="option in options"
          :key="option.value"
          :value="option.value"
        >
          {{ option.label }}
        </option>
      </select>
      <!-- Custom Chevron icon -->
      <div class="absolute inset-y-0 right-0 flex items-center px-3.5 pointer-events-none text-slate-400">
        <svg class="h-4 w-4 fill-current" viewBox="0 0 20 20">
          <path d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z" />
        </svg>
      </div>
    </div>
    <span v-if="error" class="text-xs text-rose-600 mt-1.5 ml-1">
      {{ error }}
    </span>
  </div>
</template>

<script setup>
defineProps({
  label: {
    type: String,
    default: ''
  },
  modelValue: {
    type: [String, Number],
    default: ''
  },
  options: {
    type: Array,
    required: true,
    default: () => []
  },
  placeholder: {
    type: String,
    default: 'Pilih salah satu...'
  },
  error: {
    type: String,
    default: ''
  },
  required: {
    type: Boolean,
    default: false
  },
  disabled: {
    type: Boolean,
    default: false
  }
})

defineEmits(['update:modelValue'])
</script>
