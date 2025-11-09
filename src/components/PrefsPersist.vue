<template>
 <section class="p-4 border">
    <h2>Настройки</h2>
    <label>
        Тёмная тема:
        <input type="checkbox" v-model="prefs.dark" />
    </label>
    <label>
        Размер шрифта:
        <select v-model="prefs.font">
            <option value="sm">Мелкий</option>
            <option value="md">Средний</option>
            <option value="lg">Крупный</option>
        </select>
    </label>
    <p>Текущие: {{ prefs }}</p>
 </section>
</template>
<script setup>
import { reactive, watch } from 'vue'
const STORAGE_KEY = 'prefs'
const saved = localStorage.getItem(STORAGE_KEY)
const prefs = reactive(saved ? JSON.parse(saved) : { dark: false, font: 'md' })
// следим за всем объектом целиком, глубокий watch:
watch(prefs, (val) => {
 localStorage.setItem(STORAGE_KEY, JSON.stringify(val))
}, { deep: true })
</script>