<template>
 <section>
    <h2>Counter</h2>
    <p>Значение: {{ count }}</p>
    <button @click="inc">+</button>
    <button @click="dec" :disabled="count === 0">-</button>
 </section>
</template>
<script setup>
import { ref } from 'vue'
const count = ref(0) //локальное состояние
function inc() { count.value++ }
function dec() { if (count.value > 0) count.value-- }
</script>
<style scoped>
section {
 padding: 4px;
 border: 1px solid #747bff;
}
</style>
