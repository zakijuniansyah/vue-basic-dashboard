<template>
  <div class="card">
    <input v-model="newTodo" placeholder="Masukan Tugas" />
    <button @click="addTodo">Tambah</button>

    <ul>
      <li v-for="(todo, index) in todos" :key="index">
        {{ todo }} <button @click="removeTodo(index)">Hapus</button>
      </li>
    </ul>

    <p v-if="todos.length === 0">Belum ada tugas 😅</p>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from "vue";

const newTodo = ref("");
const todos = ref([]);

// load
onMounted(() => {
  const saved = localStorage.getItem("todos");
  if (saved) {
    todos.value = JSON.parse(saved);
  }
});

// save
watch(
  todos,
  (newValue) => {
    localStorage.setItem("todos", JSON.stringify(newValue));
  },
  { deep: true },
);

function addTodo() {
  if (newTodo.value !== "") {
    todos.value.push(newTodo.value);
    newTodo.value = "";
  }
}

function removeTodo(index) {
  todos.value.splice(index, 1);
}
</script>
