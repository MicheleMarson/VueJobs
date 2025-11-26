<script setup>
import { RouterLink, useRoute } from 'vue-router'
import logo from '@/assets/vuelogo.png'

const isActiveLink = (routePath) => {
  const route = useRoute()
  return route.path === routePath
}
</script>
<template>
  <nav class="bg-green-800 text-white p-6 flex items-center gap-2 justify-center">
    <img class="h-12 p-2" :src="logo" alt="" />
    <RouterLink
      to="/"
      :class="[
        isActiveLink('/') ? 'bg-green-900' : 'hover:bg-green-700 hover:text-white',
        'p-2',
        'cursor-pointer',
        'rounded-md',
      ]"
      >Home</RouterLink
    >
    <RouterLink
      to="/jobs"
      :class="[
        isActiveLink('/jobs') ? 'bg-green-900' : 'hover:bg-green-700 hover:text-white',
        'p-2',
        'cursor-pointer',
        'rounded-md',
      ]"
      >Jobs</RouterLink
    >
    <RouterLink
      to="/jobs/add"
      :class="[
        isActiveLink('/about') ? 'bg-green-900' : 'hover:bg-green-700 hover:text-white',
        'p-2',
        'cursor-pointer',
        'rounded-md',
      ]"
      >Add Job</RouterLink
    >
  </nav>
</template>
