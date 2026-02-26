<template>
  <div class="container">
    <div class="header">
      <h2>Produkte</h2>
      <button @click="logout">Logout</button>
    </div>

    <ul>
      <li v-for="product in products" :key="product.id">
        {{ product.name }}
      </li>
    </ul>

    <p v-if="error" class="error">{{ error }}</p>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const products = ref([])
const error = ref('')

const fetchProducts = async () => {
  try {
    const response = await fetch(
        'https://ipt71.kuno-schuerch.bbzwinf.ch/product/list'
    )

    if (!response.ok) {
      throw new Error('Produkte konnten nicht geladen werden')
    }

    products.value = await response.json()
  } catch (err) {
    error.value = err.message
  }
}

const logout = () => {
  router.push('/login')
}

onMounted(fetchProducts)
</script>

<style scoped>
.container {
  max-width: 600px;
  margin: 50px auto;
}
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
button {
  background: #c0392b;
  color: white;
  border: none;
  padding: 8px 12px;
}
.error {
  color: red;
}
</style>