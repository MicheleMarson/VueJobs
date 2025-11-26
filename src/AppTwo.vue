<script>
export default {
  data() {
    return {
      name: 'Johnny',
      status: 'active',
      tasks: ['task 1', 'tast 2', 'task 3'],
      link: 'https://google.com',
    }
  },

  methods: {
    toggleStatus() {
      if (this.status == 'active') {
        this.status = 'inactive'
      } else {
        this.status = 'active'
      }
    },
  },
}
</script>

<template>
  <h1>My name is {{ name }}</h1>
  <p v-if="status === 'active'">User active</p>
  <p v-else>User inactive</p>
  <h3>Tasks</h3>
  <ul>
    <li v-for="task in tasks" :key="task">
      {{ task }}
    </li>
  </ul>
  <a v-bind:href="link">Go to google</a>
  <!-- or <a :href="link">Go to google</a> -->

  <button v-on:click="toggleStatus">Change status</button>
  <!-- or <button @click="toggleStatus">Change status</button> -->
</template>
