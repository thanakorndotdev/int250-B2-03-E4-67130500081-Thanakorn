<script setup>
import BaseBadge from './BaseBadge.vue'
import BaseButton from './BaseButton.vue'

defineProps({
  badgeLabel: {
    type: String,
    required: true,
  },
  title: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    default: 'A reusable component designed to display structured content in a clean, accessible layout.',
  },
})
</script>

<template>
  <article class="flex flex-col rounded-xl border border-gray-100 bg-white shadow-sm overflow-hidden">
    <div class="flex items-center justify-between px-5 py-4 border-b border-gray-100">
      <BaseBadge :variant="'info'">{{ badgeLabel }}</BaseBadge>
      <span class="text-xs font-medium text-gray-400 tracking-wide">Reusable</span>
    </div>

    <div class="flex flex-col flex-1 gap-3 p-5">
      <h3 class="text-base font-bold text-gray-900 leading-snug">{{ title }}</h3>
      <p class="text-sm text-gray-500 leading-relaxed flex-1">{{ description }}</p>

      <div class="pt-1">
        <BaseButton variant="outline" class="w-full sm:w-auto">View Details</BaseButton>
      </div>
    </div>
  </article>
</template>
