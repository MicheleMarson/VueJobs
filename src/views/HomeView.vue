<script setup>
import HeroItem from '@/components/HeroItem.vue'
import HomeCards from '@/components/HomeCards.vue'
import JobListings from '@/components/JobListings.vue'
</script>
<template>
  <HeroItem title="Test title" />
  <HomeCards />
  <JobListings :limit="2" :showButton="true" />
</template>
