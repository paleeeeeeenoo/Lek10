<template>
 <section class="p-4 border">
    <h2>Заказ</h2>
    <label>Цена, ₽: <input v-model.number="price" type="number" min="0" /></label>
    <label>Кол-во: <input v-model.number="qty" type="number" min="1" /></label>
    <p>Итого (без скидки): {{ subtotal }}</p>
    <p>Скидка 10%: {{ discount }}</p>
    <p><b>К оплате: {{ total }}</b></p>
 </section>
</template>
<script setup>
import { ref, computed } from 'vue'
const price = ref(100)
const qty = ref(1)
// производные:
const subtotal = computed(() => price.value * qty.value)
const discount = computed(() => Math.round(subtotal.value * 0.10))
const total = computed(() => subtotal.value - discount.value)
</script>
