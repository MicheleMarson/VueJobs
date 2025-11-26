<script setup>
import { onMounted, ref } from 'vue'

const name = ref('John Doe')
const status = ref('active')
const tasks = ref(['Task one', 'task two', 'task tree'])
const newTask = ref('')

const toggleStatus = () => {
  if (status.value == 'active') {
    status.value = 'inactive'
  } else {
    status.value = 'active'
  }
}

const addTask = () => {
  if (newTask.value.trim() !== '') {
    tasks.value.push(newTask.value)
    newTask.value = ''
  }
}

const deleteTask = (index) => {
  tasks.value.splice(index, 1)
}

onMounted(async () => {
  try {
    const res = await fetch('https://jsonplaceholder.typicode.com/todos')
    const data = await res.json()
    tasks.value = data.map((task) => task.title)
  } catch (error) {
    console.log('Error', error)
  }
})
</script>

<template>
  <h1>My name is {{ name }}</h1>
  <p v-if="status === 'active'">User active</p>
  <p v-else>User inactive</p>

  <form @submit.prevent="addTask">
    <label for="newTask">Add Task</label>
    <input type="text" id="newTask" name="newTask" v-model="newTask" />
    <button type="submit">Submit</button>
  </form>
  <h3>Tasks</h3>
  <ul>
    <li v-for="(task, index) in tasks" :key="task">
      {{ task }}
      <button @click="deleteTask(index)">Delete</button>
    </li>
  </ul>
  <a v-bind:href="link">Go to google</a>
  <!-- or <a :href="link">Go to google</a> -->

  <button v-on:click="toggleStatus">Change status</button>
  <!-- or <button @click="toggleStatus">Change status</button> -->
</template>
