<script setup></script>

<template>
 <main class="grid">
  <ProductCard title="Кружка" :price="500" @add-to-cart="onAdd"/>
  <ProductCard title="Тарелка" :price="700" @add-to-cart="onAdd"/>
  <section class="p-4 border">
  <h2>Корзина (локально в App)</h2>
  <div v-for="(item,i) in cart" :key="i">
    {{ item.title }} × {{ item.qty }} = {{ item.qty * item.price }} ₽
  </div>
  <p><b>Итого: {{ total }}</b></p>
  </section>
 </main>
 <section>
  <CounterDemo/>
 </section>
 <section>
  <ProfileForm/>
 </section>
 <section>
  <ComputedDemo/>
 </section>
 <section>
  <PrefsPersist/>
 </section>
</template>
<script setup>
import { ref, computed } from 'vue'
import ProductCard from './components/ProductCard.vue'
import CounterDemo from './components/CounterDemo.vue'
import ProfileForm from './components/ProfileForm.vue'
import ComputedDemo from './components/ComputedDemo.vue'
import PrefsPersist from './components/PrefsPersist.vue'
const cart = ref([]) // ← без типов
function onAdd(item) {
 cart.value.push(item)
}
const total = computed(() =>
 cart.value.reduce((s, i) => s + i.price * i.qty, 0)
)
</script>
<style>
.grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
</style>