<script setup>
import { RouterLink } from 'vue-router'
import { defineProps, ref, computed } from 'vue'

const props = defineProps({
  job: Object,
})

const showFullDesc = ref(false)

const toggleDesc = () => {
  showFullDesc.value = !showFullDesc.value
}

const truncatedDesc = computed(() => {
  let desc = props.job.description
  if (!showFullDesc.value) {
    desc = desc.substring(0, 90) + '...'
  }
  return desc
})
</script>
<template>
  <div class="p-2 bg-white rounded">
    <small>{{ job.type }}</small>
    <h4 class="font-bold">{{ job.title }}</h4>
    <p class="my-2">
      {{ truncatedDesc }}
      <span @click="toggleDesc" class="text-green-500 inline hover:text-green-600 cursor-pointer">
        {{ showFullDesc ? 'Less' : 'More' }}
      </span>
    </p>

    <p class="text-green-500 border-b-2 border-gray-200">{{ job.salary }} / Year</p>
    <small class="text-red-500">
      <i class="pi pi-map-marker text-orange-700"></i>
      {{ job.location }}
    </small>
    <RouterLink
      :to="'/jobs/' + job.id"
      class="my-2 block bg-green-500 text-center text-white p-2 w-full rounded cursor-pointer hover:bg-green-600"
    >
      Read More
    </RouterLink>
  </div>
</template>
