<template>
  <div>
    <h2>Product List (Watch Example)</h2>

    <label>
      Search:
      <input v-model="searchTerm" placeholder="Type to search..." />
    </label>

    <ul v-if="filteredProducts.length > 0">
      <li v-for="p in filteredProducts" :key="p.id">
        {{ p.price }} - {{ p.name }}
      </li>
    </ul>

    <p v-else>No Product Available</p>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'


const products = ref([
  { id: 1, name: "Laptop", price: 20000 },
  { id: 2, name: "Monitor", price: 2000 },
  { id: 3, name: "Mouse", price: 200 },
  { id: 4, name: "Keyboard", price: 2000 }
])

const searchTerm = ref('')
const filteredProducts = ref([...products.value]) 


watch(searchTerm, (newValue) => {
  filteredProducts.value = products.value.filter((p) =>
    p.name.toLowerCase().includes(newValue.toLowerCase())
  )
})
</script>

<style scoped>
.order li {
  list-style: none;
}
</style>
