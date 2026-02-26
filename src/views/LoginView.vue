<template>
  <div class="container">
    <h2>Login</h2>

    <form @submit.prevent="login">
      <input v-model="username" type="email" placeholder="E-Mail" required />
      <input v-model="password" type="password" placeholder="Passwort" required />
      <button type="submit">Login</button>
    </form>

    <p v-if="error" class="error">{{ error }}</p>

    <router-link to="/register">Noch kein Konto?</router-link>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const username = ref('')
const password = ref('')
const error = ref('')

const login = async () => {
  error.value = ''

  try {
    const response = await fetch(
        'https://ipt71.kuno-schuerch.bbzwinf.ch/user/login',
        {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            username: username.value,
            password: password.value
          })
        }
    )

    if (!response.ok) {
      throw new Error('Login fehlgeschlagen')
    }

    router.push('/products')
  } catch (err) {
    error.value = err.message
  }
}
</script>

<style scoped>
.container {
  max-width: 400px;
  margin: 50px auto;
  display: flex;
  flex-direction: column;
}
input, button {
  margin: 8px 0;
  padding: 10px;
}
button {
  background: #27ae60;
  color: white;
  border: none;
}
.error {
  color: red;
}
</style>