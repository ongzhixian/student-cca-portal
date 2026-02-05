<template>
<form @submit.prevent="LogIn">
    <label for="username">Username</label>
    <input name="username" type="text" id="username" placeholder="Username"
           autocomplete="off"
           v-model="loginCredentials.username" />
    <span></span>

    <label for="password">Password</label>
    <input name="password" type="password" id="password" placeholder="Password"
           autocomplete="off"
           v-model="loginCredentials.password" />
    <span></span>

    <button type="submit" @click="LogIn">Log In</button>
    <span></span>
    <span></span>
</form>
</template>

<script setup>
import { ref, onMounted, getCurrentInstance } from 'vue';
import { useRouter, useRoute } from 'vitepress';

const $self = getCurrentInstance();
const currentRoute = useRoute();
const router = useRouter();

const isSignedIn = ref(false);
const loginCredentials = ref({
  username: '',
  password: ''
});

onMounted(() => {
  // router.go;
  //isSignedIn.value = true;

});

async function LogIn() {
  console.log('TODO: LogIn', JSON.stringify(loginCredentials.value));

  if ((loginCredentials.value.username==='zhixian')
      && (loginCredentials.value.password==='password')) {
  }

  // const response = await fetch('some url', {
  //   method: 'POST',
  //   headers: {
  //     'Content-Type': 'application/json',
  //   },
  //   body: JSON.stringify(userLoginCredentials.value)
  // })

}

</script>

<style scoped>
form {
  margin-top: 1rem;
  display: grid;
  grid-template-columns: 5rem 10rem auto;
  grid-template-rows: auto auto auto;
  gap: 10px;
}

label {
  padding: 0.2rem;
}

input {
  border: 2px solid var(--sr-primary);
  border-radius: 5px;
  padding: 0.2rem;
}

button {
  border: 4px groove var(--sr-action);
  //color: var(--sr-action);
  font-weight: bold;
  //background-color: var(--sr-action);
  border-radius: 5px;
  padding: .2rem .4rem;
}

button:hover {
  border-style: inset;
}
</style>