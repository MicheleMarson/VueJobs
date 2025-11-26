<script setup>
import { RouterLink } from 'vue-router'
import CardItem from './CardItem.vue'
</script>
<template>
  <section class="m-3 space-y-4">
    <CardItem>
      <h4 class="text-xl font-extrabold">For Developers</h4>
      <p>Browse our Vue jobs and start your career today</p>
      <RouterLink to="/jobs" class="bg-black p-2 text-white rounded-xl cursor-pointer"
        >Browse Jobs</RouterLink
      >
    </CardItem>
    <CardItem bg="bg-green-100">
      <h4 class="text-xl font-extrabold">For Employers</h4>
      <p>List your job to find the perfect developer for the role</p>
      <RouterLink to="/jobs/add" class="bg-green-700 p-2 text-white rounded-xl cursor-pointer"
        >Add Job</RouterLink
      >
    </CardItem>
  </section>
</template>
