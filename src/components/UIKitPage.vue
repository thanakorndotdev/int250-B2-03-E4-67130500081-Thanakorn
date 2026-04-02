<script setup>
import BaseButton from './ui/BaseButton.vue'
import BaseBadge from './ui/BaseBadge.vue'
import BaseCard from './ui/BaseCard.vue'

const cards = [
  {
    badgeLabel: 'New',
    title: 'Basic Card',
    description:
      'A simple reusable card for general content blocks in a dashboard or landing page.',
  },
  {
    badgeLabel: 'Profile',
    title: 'Student Profile Card',
    description:
      'A profile summary card showing student status, program, and quick information',
  },
  {
    badgeLabel: 'Event',
    title: 'Event Card',
    description:
      'A reusable event component for workshops, seminars, or hackathon activities.',
  },
]
</script>

<template>
  <div class="min-h-screen bg-gray-50 font-sans">
    <div class="max-w-5xl mx-auto px-4 py-14 space-y-10">

      <header class="space-y-3">
        <p class="text-xs font-bold uppercase tracking-widest text-blue-600">
          Tailwind CSS + Vue.js
        </p>
        <h1 class="text-4xl font-extrabold text-gray-900 leading-tight">
          UI Kit Page Listing
        </h1>
        <p class="text-base text-gray-500 max-w-xl leading-relaxed">
          This page demonstrates reusable UI patterns including buttons, badges, alerts, form controls, cards, and responsive layout sections.
        </p>
      </header>

      <section class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm space-y-5">
        <div class="space-y-1">
          <h2 class="text-lg font-bold text-gray-900">1. Buttons</h2>
          <p class="text-sm text-gray-400">Reusable action styles for primary, secondary, outline, and disables states.</p>
        </div>

        <div class="flex flex-wrap gap-3">
          <BaseButton variant="primary">Primary Button</BaseButton>
          <BaseButton variant="secondary">Secondary Button</BaseButton>
          <BaseButton variant="outline">Outline Button</BaseButton>
          <BaseButton variant="disabled">Disabled Button</BaseButton>
        </div>
      </section>

      <section class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm space-y-5">
        <div class="space-y-1">
          <h2 class="text-lg font-bold text-gray-900">2. Badges</h2>
          <p class="text-sm text-gray-400">Small reusable labels for category, state, or indication.</p>
        </div>

        <div class="flex flex-wrap gap-3">
          <BaseBadge variant="success">Success</BaseBadge>
          <BaseBadge variant="warning">Warning</BaseBadge>
          <BaseBadge variant="error">Error</BaseBadge>
          <BaseBadge variant="neutral">Neutral</BaseBadge>
        </div>
      </section>

      <section class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm space-y-5">
        <div class="space-y-1">
          <h2 class="text-lg font-bold text-gray-900">3. Alerts</h2>
          <p class="text-sm text-gray-400">Reusable feedback messages for success, waring, and error states.</p>
        </div>

        <div class="space-y-3">
          <div class="flex gap-3 rounded-xl border-l-4 border-green-500 bg-green-50 px-5 py-4">
            <div>
              <p class="text-sm font-semibold text-green-800">Success</p>
              <p class="text-sm text-green-700 mt-0.5">
                Your profile has been updated successfully.
              </p>
            </div>
          </div>

          <div class="flex gap-3 rounded-xl border-l-4 border-yellow-400 bg-yellow-50 px-5 py-4">
            <div>
              <p class="text-sm font-semibold text-amber-800">Warning</p>
              <p class="text-sm text-amber-700 mt-0.5">
                Please review the form before submitting.
              </p>
            </div>
          </div>

          <div class="flex gap-3 rounded-xl border-l-4 border-red-500 bg-red-50 px-5 py-4">
            <div>
              <p class="text-sm font-semibold text-red-800">Error</p>
              <p class="text-sm text-red-700 mt-0.5">
                Something went wrong. Please try again later.
              </p>
            </div>
          </div>
        </div>
      </section>

      <section class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm space-y-6">
        <div class="space-y-1">
          <h2 class="text-lg font-bold text-gray-900">4. Form Controls</h2>
          <p class="text-sm text-gray-400">Consistent form patterns with labels, helper text, and validation style.</p>
        </div>

        <form class="space-y-6">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
            <div class="space-y-1.5">
              <label for="fullName" class="block text-sm font-medium text-gray-700">
                Full Name
              </label>
              <input
                id="fullName"
                type="text"
                placeholder="Enter your full name"
                class="w-full rounded-lg border border-gray-200 bg-white px-4 py-2.5 text-sm text-gray-800 placeholder-gray-400 shadow-sm focus:border-blue-400 focus:outline-none focus:ring-2 focus:ring-blue-100 transition"
              />
              <p class="text-xs text-gray-400">Use a clear and complete student name.</p>
            </div>

            <div class="space-y-1.5">
              <label for="email" class="block text-sm font-medium text-gray-700">
                Email Address
              </label>
              <input
                id="email"
                type="email"
                placeholder="Enter your email"
                class="w-full rounded-lg border border-gray-200 bg-white px-4 py-2.5 text-sm text-gray-800 placeholder-gray-400 shadow-sm focus:border-blue-400 focus:outline-none focus:ring-2 focus:ring-blue-100 transition"
              />
              <p class="text-xs text-gray-400">Example: student@mail.kmutt.ac.th</p>
            </div>
          </div>

          <div class="space-y-1.5">
            <label for="role" class="block text-sm font-medium text-gray-700">Role</label>
            <select
              id="role"
              class="w-full rounded-lg border border-gray-200 bg-white px-4 py-2.5 text-sm text-gray-800 shadow-sm focus:border-blue-400 focus:outline-none focus:ring-2 focus:ring-blue-100 transition"
            >
              <option value="" disabled>Select your role</option>
            </select>
          </div>

          <div class="space-y-1.5">
            <label for="message" class="block text-sm font-medium text-gray-700">Message</label>
            <textarea
              id="message"
              rows="4"
              placeholder="Type your message here"
              class="w-full rounded-lg border border-gray-200 bg-white px-4 py-2.5 text-sm text-gray-800 placeholder-gray-400 shadow-sm focus:border-blue-400 focus:outline-none focus:ring-2 focus:ring-blue-100 transition resize-none"
            />
            <p class="text-xs text-red-500">This is an example of validation/helper text styling.</p>
          </div>

          <div>
            <BaseButton variant="primary" type="submit">Submit Form</BaseButton>
          </div>
        </form>
      </section>

      <section class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm space-y-5">
        <div class="space-y-1">
          <h2 class="text-lg font-bold text-gray-900">5. Cards</h2>
          <p class="text-sm text-gray-400">Responsive card layout for reusable content blocks such as event, profile, or product cards.</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
          <BaseCard
            v-for="card in cards"
            :key="card.title"
            :badge-label="card.badgeLabel"
            :title="card.title"
            :description="card.description"
          />
        </div>
      </section>

      <section class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm space-y-5">
        <div class="space-y-1">
          <h2 class="text-lg font-bold text-gray-900">6. Responsive Layout Example</h2>
          <p class="text-sm text-gray-400">A reusable section layout with content on the left and summary panel on the right.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
          <div class="md:col-span-2 rounded-xl bg-gray-50 p-6 space-y-3">
            <h3 class="text-base font-bold text-gray-800">Main Content Area</h3>
            <p class="text-sm text-gray-500 leading-relaxed">
              This area can be used for dashboard content, a feature section, course details, or product description. It demonstrates a simple reusable container pattern with consistent padding, rounded corners, and spacing.
            </p>
          </div>

          <div class="rounded-xl bg-blue-600 p-6 flex flex-col gap-4 justify-between">
            <div class="space-y-2">
              <h3 class="text-base font-bold text-white">Summary Panel</h3>
              <p class="text-sm text-blue-100 leading-relaxed">
               This panel can be reused for quick stats, announcements, or call-to-action content.
              </p>
            </div>
            <div>
              <button
                class="inline-flex items-center justify-center px-5 py-2 rounded-lg bg-white text-blue-700 text-sm font-semibold hover:bg-blue-50 transition-colors focus:outline-none focus-visible:ring-2 focus-visible:ring-white"
              >
                Learn More
              </button>
            </div>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>
