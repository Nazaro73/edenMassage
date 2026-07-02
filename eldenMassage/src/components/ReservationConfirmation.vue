<template>
  <div class="confirm-page">
    <div class="confirm-card">
      <img class="confirm-logo" src="@/img/logo.png" alt="Eden Headspa" />

      <!-- Chargement / traitement -->
      <template v-if="phase === 'loading'">
        <div class="confirm-spinner"></div>
        <h1 class="confirm-title">Vérification de votre paiement…</h1>
        <p class="confirm-text">Merci de patienter quelques instants.</p>
      </template>

      <!-- Payé -->
      <template v-else-if="isPaid">
        <div class="confirm-icon success">✓</div>
        <h1 class="confirm-title">Réservation confirmée !</h1>
        <p class="confirm-text">
          Merci, votre paiement a bien été reçu.
          <template v-if="data && data.service">
            <br />Nous vous attendons pour votre <strong>{{ data.service }}</strong>
            <template v-if="data.startTime"> le <strong>{{ formatDateTime(data.startTime) }}</strong></template>.
          </template>
        </p>
        <p class="confirm-sub">Un email de confirmation vous a été envoyé.</p>
      </template>

      <!-- Échec -->
      <template v-else-if="isFailed">
        <div class="confirm-icon fail">✕</div>
        <h1 class="confirm-title">Paiement non abouti</h1>
        <p class="confirm-text">
          Votre paiement n'a pas pu être finalisé, votre réservation n'est donc pas confirmée.
          Vous pouvez réessayer depuis notre page de réservation.
        </p>
      </template>

      <!-- En cours (webhook pas encore reçu) -->
      <template v-else>
        <div class="confirm-icon pending">⏳</div>
        <h1 class="confirm-title">Paiement en cours de traitement</h1>
        <p class="confirm-text">
          Votre paiement est en cours de validation. Vous recevrez un email dès qu'il sera confirmé.
        </p>
      </template>

      <button class="confirm-button" @click="backHome">Retour au site</button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { RESERVATION_API, RESERVATION_KEY } from '@/reservationConfig'

const phase = ref('loading')
const data = ref(null)

const isPaid = computed(() => data.value && data.value.paymentStatus === 'paid')
const isFailed = computed(
  () => data.value && ['failed', 'canceled', 'expired'].includes(data.value.paymentStatus)
)

function formatDateTime(iso) {
  return new Date(iso).toLocaleString('fr-FR', {
    weekday: 'long',
    day: 'numeric',
    month: 'long',
    hour: '2-digit',
    minute: '2-digit'
  })
}

function backHome() {
  window.location.assign(window.location.pathname)
}

const sleep = (ms) => new Promise((r) => setTimeout(r, ms))

async function fetchStatus(token) {
  try {
    const res = await fetch(`${RESERVATION_API}/payment-status?token=${encodeURIComponent(token)}`, {
      headers: { 'X-Api-Key': RESERVATION_KEY }
    })
    return res.ok ? await res.json() : null
  } catch {
    return null
  }
}

onMounted(async () => {
  const token = new URLSearchParams(window.location.search).get('token')
  if (!token) {
    phase.value = 'done'
    return
  }
  // Le webhook Mollie peut arriver 1-2s après le retour : on interroge quelques fois.
  for (let i = 0; i < 6; i++) {
    const res = await fetchStatus(token)
    data.value = res
    const s = res && res.paymentStatus
    if (s && s !== 'open' && s !== 'pending') break
    await sleep(2000)
  }
  phase.value = 'done'
})
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Inter:wght@300;400;500&display=swap');

.confirm-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  background: linear-gradient(135deg, #d8c3a5 0%, #c6a68e 100%);
  font-family: 'Inter', sans-serif;
}

.confirm-card {
  background: #fff;
  border-radius: 24px;
  padding: 3rem 2.5rem;
  max-width: 480px;
  width: 100%;
  text-align: center;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.2);
}

.confirm-logo {
  width: 64px;
  height: 64px;
  object-fit: contain;
  margin-bottom: 1.5rem;
}

.confirm-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.8rem;
  color: #2c2c2c;
  margin-bottom: 1rem;
}

.confirm-text {
  color: #555;
  font-size: 1.05rem;
  line-height: 1.7;
  margin-bottom: 0.5rem;
}
.confirm-text strong { color: #2c2c2c; text-transform: capitalize; }
.confirm-sub { color: #999; font-size: 0.9rem; margin-top: 0.8rem; }

.confirm-icon {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2.5rem;
  margin: 0 auto 1.5rem;
  color: #fff;
}
.confirm-icon.success { background: #6cae8f; }
.confirm-icon.fail { background: #d98a8a; }
.confirm-icon.pending { background: #d8c3a5; }

.confirm-spinner {
  width: 48px;
  height: 48px;
  border: 4px solid #ece5db;
  border-top-color: #c6a68e;
  border-radius: 50%;
  margin: 0 auto 1.5rem;
  animation: spin 0.9s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }

.confirm-button {
  margin-top: 2rem;
  padding: 0.9rem 2.5rem;
  background: #c6a68e;
  color: #fff;
  border: none;
  border-radius: 50px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}
.confirm-button:hover { background: #b39578; transform: translateY(-2px); }
</style>
