<script setup>
import { useHead } from '@unhead/vue'
import { useSeo } from '@/composables/useSeo.js'
import ProductDirectory from '@/components/ProductDirectory.vue'

useSeo({
  title: 'Page not found | Modern Sign & Engraving Corp',
  description: 'The page you are looking for could not be found.',
  path: '/404',
})

useHead({
  meta: [{ name: 'robots', content: 'noindex' }],
})
</script>

<template>
  <section class="py-16 sm:py-24">
    <div class="mx-auto max-w-7xl px-6 lg:px-8">
      <h1 class="max-w-[24ch] text-5xl font-semibold tracking-tight text-balance text-zinc-950">Page not found</h1>
      <p class="mt-6 max-w-[48ch] text-lg/8 text-pretty text-zinc-600">The page you are looking for could not be found. It may have moved, or the address may be mistyped.</p>
      <div class="mt-10 flex flex-wrap items-center gap-x-6 gap-y-4">
        <RouterLink to="/" class="rounded-full bg-brand-500 px-4 py-2.5 text-base/7 font-semibold text-zinc-950 hover:bg-brand-400 sm:text-sm/6">Go to the homepage</RouterLink>
        <RouterLink to="/contact" class="text-base/7 font-semibold text-zinc-950 sm:text-sm/6">Contact us <span aria-hidden="true">&rarr;</span></RouterLink>
      </div>
    </div>
  </section>
  <section class="border-t border-zinc-950/5 py-16 sm:py-24">
    <div class="mx-auto max-w-7xl px-6 lg:px-8">
      <ProductDirectory heading="Our products" />
    </div>
  </section>
</template>
