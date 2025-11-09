<template>
 <article class="p-4 border">
    <h3>{{ title }}</h3>
    <p>Цена: {{ price }} ₽</p>
    <div>
        <button @click="dec" :disabled="qty === 1">-</button>
        <input type="number" min="1" v-model.number="qty" style="width:80px" />
        <button @click="inc">+</button>
    </div>
    <button @click="add">В корзину</button>
 </article>
</template>
<script setup>
import { ref } from 'vue'
const props = defineProps({ title: String, price: Number })
const emit = defineEmits(['add-to-cart']) // ← без типизации
const qty = ref(1)
function inc(){ qty.value++ }
function dec(){ if (qty.value > 1) qty.value-- }
function add(){ emit('add-to-cart', { title: props.title, price: props.price, qty: qty.value }) }
</script>