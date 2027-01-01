<template>
  <div class="d-flex flex-column align-items-center justify-content-center site-lock">
    <form
      class="d-flex flex-column gap-2 lock-form"
      @submit.prevent="unlock"
    >
      <h4 class="mt-0 mb-0">This site is private</h4>
      <p class="text-secondary mb-1">Enter the password to continue.</p>
      <input
        v-model="password"
        type="password"
        class="form-control"
        placeholder="Password"
        autocomplete="current-password"
      />
      <p
        v-if="error"
        class="text-danger small mb-0"
      >{{ error }}</p>
      <button
        class="btn btn-warning"
        type="submit"
        :disabled="busy"
      >Submit</button>
      <small class="text-secondary mt-2">
        Students: <RouterLink to="/classes">go to your class page</RouterLink>.
      </small>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { RouterLink } from 'vue-router'
import { login } from '@/composables/auth'

const emit = defineEmits(['unlocked'])

const password = ref('')
const error = ref('')
const busy = ref(false)

// Only the admin password opens the rest of the site
const unlock = async () => {
  error.value = ''
  busy.value = true

  try {
    if ((await login(password.value)) === 'admin') {
      password.value = ''
      emit('unlocked')
    } else {
      error.value = 'Incorrect password. Please try again.'
    }
  } catch {
    error.value = 'Could not reach the server. Please try again.'
  } finally {
    busy.value = false
  }
}
</script>

<style scoped>
.site-lock {
  min-height: 70vh;
}

.lock-form {
  width: min(320px, 100%);
}
</style>
