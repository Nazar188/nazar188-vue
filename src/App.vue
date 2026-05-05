<template>
  <div class="app">
    <h1>📝 Мій список завдань</h1>
    <div class="input-row">
      <input v-model="newTask" @keyup.enter="addTask" placeholder="Нове завдання..." />
      <button @click="addTask">Додати</button>
    </div>
    <ul>
      <li v-for="(task, i) in tasks" :key="i" :class="{ done: task.done }">
        <span @click="task.done = !task.done">{{ task.text }}</span>
        <button @click="tasks.splice(i, 1)">🗑</button>
      </li>
    </ul>
    <p v-if="tasks.length === 0">Завдань немає 🎉</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const newTask = ref('')
const tasks = ref([])
function addTask() {
  if (newTask.value.trim()) {
    tasks.value.push({ text: newTask.value, done: false })
    newTask.value = ''
  }
}
</script>

<style>
body { background: #1a1a2e; color: white; font-family: sans-serif; }
.app { max-width: 500px; margin: 50px auto; padding: 20px; }
h1 { text-align: center; }
.input-row { display: flex; gap: 10px; margin: 20px 0; }
input { flex: 1; padding: 10px; border-radius: 8px; border: none; }
button { padding: 10px 20px; background: #7c3aed; color: white; border: none; border-radius: 8px; cursor: pointer; }
ul { list-style: none; padding: 0; }
li { display: flex; justify-content: space-between; padding: 10px; background: #16213e; margin: 8px 0; border-radius: 8px; }
.done span { text-decoration: line-through; opacity: 0.5; }
</style>
