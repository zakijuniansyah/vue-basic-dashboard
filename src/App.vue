<script setup>
import Counter from "./components/Counter.vue";
import Todo from "./components/Todo.vue";
</script>

<template>
  <div class="container">
    <h1>Vue Dashboard</h1>

    <div class="grid">
      <Counter />
      <Todo />
    </div>
  </div>
</template>
