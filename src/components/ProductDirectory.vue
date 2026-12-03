<script setup>
import { products } from '@/data/products.js'

defineProps({ heading: { type: String, default: 'What we make' } })
</script>

<template>
  <div>
    <h2 class="text-3xl font-semibold tracking-tight text-balance text-zinc-950">{{ heading }}</h2>
    <ul role="list" class="mt-10 grid grid-cols-1 gap-x-8 gap-y-8 sm:grid-cols-2 lg:grid-cols-3">
      <li v-for="product in products" :key="product.slug" class="border-t border-zinc-950/10 pt-4">
        <RouterLink :to="`/${product.slug}`" class="text-base/7 font-semibold text-zinc-950 hover:text-brand-700">{{ product.name }}</RouterLink>
        <p class="mt-1 text-base/7 text-pretty text-zinc-600 sm:text-sm/6">{{ product.summary }}</p>
      </li>
    </ul>
  </div>
</template>
