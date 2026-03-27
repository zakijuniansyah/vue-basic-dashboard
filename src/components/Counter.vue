<template>
  <div class="card">
    <h2>Counter</h2>
    <p :style="{ color: count > 0 ? 'green' : 'red' }">{{ count }}</p>
    <button @click="increment">+</button>
    <button @click="decrement">-</button>
    <button @click="reset">Reset</button>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from "vue";

const count = ref(0);

// load
onMounted(() => {
  const saved = localStorage.getItem("count");
  if (saved) {
    count.value = parseInt(saved);
  }
});

// save
watch(count, (newValue) => {
  localStorage.setItem("count", newValue);
});

function increment() {
  count.value++;
}

function decrement() {
  count.value--;
}

function reset() {
  count.value = 0;
}
</script>
