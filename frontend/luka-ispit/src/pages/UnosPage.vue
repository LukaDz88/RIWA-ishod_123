<template>
  <q-page padding>
    <div class="q-pa-md" style="max-width: 400px">
      <q-form class="q-gutter-md">
        <q-input
          filled
          v-model="ime"
          label="Vase ime *"
          hint="Ime"
          lazy-rules
          :rules="[val => (val && val.length > 0) || 'Please type something']"
          />

        <q-input
          filled
          v-model="prezime"
          label="Vase prezime *"
          hint="Prezime"
          lazy-rules
          :rules="[val => (val && val.length > 0) || 'Please type something']"
          />

        <div>
          <q-btn 
            label="Spremi" 
            type="spremi" 
            color="primary"
            @click="spremanje" />
        </div>
      </q-form>
    </div>
    <div class="q-pa-md row items-start q-gutter-md">
      <q-card class="my-card">
        <q-card-section>
          {{ korisnik}}
        </q-card-section>
      </q-card>
    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const ime = ref('')
const prezime = ref('')
const korisnik = ref('')

function spremanje(){
  korisnik.value=ime.value + ' ' + prezime.value
}

</script>
