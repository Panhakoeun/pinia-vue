<template>
  <div class="section">
    <h2>Todo List</h2>

    <input v-model="title" placeholder="New Todo" />

    <button @click="addTodo">Add Todo</button>

    <ul>
      <li v-for="todo in todoStore.todos" :key="todo.id">
        <div>
          <input type="checkbox" @change="todoStore.toggleTodo(todo.id)" />

          {{ todo.title }}
        </div>

        <button class="delete" @click="todoStore.deleteTodo(todo.id)">Delete</button>
      </li>
    </ul>

    <div class="stats">
      <p>Total: {{ todoStore.totalTodos }}</p>

      <p>Completed: {{ todoStore.completedTodos.length }}</p>

      <p>Pending: {{ todoStore.pendingTodos.length }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useTodoStore } from '../stores/todoStore'

const todoStore = useTodoStore()

const title = ref('')

function addTodo() {
  if (title.value) {
    todoStore.addTodo(title.value)

    title.value = ''
  }
}
</script>
