<template>
 <section class="p-4 border">
    <h2>Профиль</h2>
    <label>Имя: <input v-model="user.name" /></label>
    <label>Возраст: <input v-model.number="user.age" type="number" min="0" /></label>
    <p>Предпросмотр: {{ user.name }} ({{ user.age }})</p>
 </section>
</template>
<script setup>
import { reactive } from 'vue'
const user = reactive({ name: 'Иван', age: 20 })
</script>

<input v-model.trim="user.name" placeholder="Имя без лишних пробелов" />
<input v-model.lazy.number="user.age" type="number" />
