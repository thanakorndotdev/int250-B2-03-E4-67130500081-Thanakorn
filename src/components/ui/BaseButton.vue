<script setup>
defineProps({
  variant: {
    type: String,
    default: 'primary',
    validator: (v) => ['primary', 'secondary', 'outline', 'disabled'].includes(v),
  },
  disabled: {
    type: Boolean,
    default: false,
  },
})
</script>

<template>
  <button
    :disabled="variant === 'disabled' || disabled"
    :class="[
      'inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-lg text-sm font-semibold transition-colors duration-150 focus:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 cursor-pointer',
      variant === 'primary'   && 'bg-blue-600 text-white hover:bg-blue-700 focus-visible:ring-blue-500',
      variant === 'secondary' && 'bg-slate-800 text-white hover:bg-slate-700 focus-visible:ring-slate-500',
      variant === 'outline'   && 'bg-white text-blue-600 border border-blue-400 hover:bg-blue-50 focus-visible:ring-blue-400',
      variant === 'disabled'  && 'bg-gray-200 text-gray-400 cursor-not-allowed',
    ]"
  >
    <slot />
  </button>
</template>
