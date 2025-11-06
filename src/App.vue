<template>
  <h3>TODO-LIST</h3>
  <form action="" class="container" method="POST" @submit.prevent="addTodo">
    <fieldset role="group">
      <input v-model="todo.title" placeholder="Add a todo" type="text">
      <button :disabled="todo.title.length === 0">Add</button>
    </fieldset>
  </form>
  <p>{{ todos.length }}</p>
  <p>{{ todos }}</p>
  <div v-if="todos.length === 0"> No todos</div>
  <div v-else>
    <ul>
      <li v-for="todo in sortedTodos()" :key="todo.id" :class="{completed: todo.completed}">
        <label>
          <input v-model="todo.completed" type="checkbox" @change="todoStatus(todo)">&nbsp;
          {{ todo.title }}&nbsp;
        </label>
      </li>
    </ul>
    <label>
      <input v-model="hideCompleted" type="checkbox">
      Hide todos completed
    </label>
  </div>
</template>
<script setup>
import {ref} from 'vue';

const todos = ref([]);
const hideCompleted = ref(false);
const todo = ref({
  id: ref(0),
  title: '',
  completed: false,
  date: Date.now()
})

const addTodo = () => {
  todos.value.push({
    id: todo.value.id++,
    title: todo.value.title,
    completed: todo.value.completed,
    date: todo.value.date
  })
  todo.value.title = '';
}
const todoStatus = (todo) => {
  todo.value.completed = !todo.value.completed;
}
const deleteTodo = (todo) => {
  todos.value = todos.value.filter((t) => t.id !== todo.id);
}

const sortedTodos = () => {
  const sortedTodos = todos.value.toSorted((a, b) => a.completed > b.completed ? 1 : -1)
  if (hideCompleted.value === true) {
    return sortedTodos.filter((t) => t.completed === false)
  }
  return sortedTodos;
}

</script>
<style>
.completed {
  text-decoration: line-through;
  opacity: .5;
}
</style>