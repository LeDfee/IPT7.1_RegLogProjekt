<template>
  <div class="container">
    <h2>Registrieren</h2>

    <form @submit.prevent="register">
      <input v-model="form.username" type="email" placeholder="E-Mail" required />
      <input v-model="form.firstname" type="text" placeholder="Vorname" required />
      <input v-model="form.lastname" type="text" placeholder="Nachname" required />
      <input v-model="form.password" type="password" placeholder="Passwort" required />

      <select v-model="form.language" required>
        <option value="de">Deutsch</option>
        <option value="en">English</option>
        <option value="fr">Français</option>
      </select>

      <button type="submit">Registrieren</button>
    </form>

    <p v-if="error" class="error">{{ error }}</p>

    <router-link to="/login">Bereits registriert?</router-link>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const error = ref('')

const form = reactive({
  username: '',
  firstname: '',
  lastname: '',
  password: '',
  language: 'de'
})

const register = async () => {
  error.value = ''

  if (form.password.length < 6) {
    error.value = 'Passwort muss mindestens 6 Zeichen haben'
    return
  }

  try {
    const response = await fetch(
        'https://ipt71.kuno-schuerch.bbzwinf.ch/user/register',
        {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(form)
        }
    )

    if (!response.ok) {
      throw new Error('Registrierung fehlgeschlagen')
    }

    router.push('/login')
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
input, select, button {
  margin: 8px 0;
  padding: 10px;
}
button {
  background: #2c3e50;
  color: white;
  border: none;
}
.error {
  color: red;
}
</style>