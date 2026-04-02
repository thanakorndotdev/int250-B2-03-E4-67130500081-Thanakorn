<script setup>
defineProps({
  variant: {
    type: String,
    default: 'neutral',
    validator: (v) => ['success', 'warning', 'error', 'neutral', 'info'].includes(v),
  },
})
</script>

<template>
  <span
    :class="[
      'inline-flex items-center px-3 py-1 rounded-full text-xs font-semibold tracking-wide',
      variant === 'success' && 'bg-green-100 text-green-700',
      variant === 'warning' && 'bg-yellow-100 text-yellow-700',
      variant === 'error'   && 'bg-red-100 text-red-700',
      variant === 'neutral' && 'bg-gray-100 text-gray-600',
      variant === 'info'    && 'bg-blue-100 text-blue-700',
    ]"
  >
    <slot />
  </span>
</template>
