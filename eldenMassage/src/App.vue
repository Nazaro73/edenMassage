<script setup>
import { ref } from 'vue'
import ReservationConfirmation from './components/ReservationConfirmation.vue'

// Après un paiement, Mollie renvoie le client sur le site avec ?token=...
// -> on affiche la page de confirmation à la place du site.
const isConfirmation = ref(new URLSearchParams(window.location.search).has('token'))
</script>

<template>
  <ReservationConfirmation v-if="isConfirmation" />
  <router-view v-else v-slot="{ Component }">
    <transition name="fade" mode="out-in">
      <component :is="Component" />
    </transition>
  </router-view>
</template>

<style>
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>
