<script setup>
import { defineProps } from 'vue'

defineProps({
  title: {
    type: String,
    default: 'Become a Vue Dev',
  },
  subtitle: {
    type: String,
    default: 'Find the Vue job that fits your skills and needs',
  },
})
</script>
<template>
  <section class="bg-green-800 text-white text-center">
    <div class="py-20 px-2">
      <h1 class="text-4xl font-bold pb-2">{{ title }}</h1>
      <p>Find the Vue job that fits your skills and needs</p>
    </div>
  </section>
</template>
