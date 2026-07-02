<template>
  <div class="resa-widget">
    <!-- Étapes -->
    <div class="resa-steps">
      <div class="resa-step" :class="{ active: step >= 1, done: step > 1 }"><span>1</span> Prestation</div>
      <div class="resa-step" :class="{ active: step >= 2, done: step > 2 }"><span>2</span> Créneau</div>
      <div class="resa-step" :class="{ active: step >= 3 }"><span>3</span> Coordonnées</div>
    </div>

    <div class="resa-card">
      <!-- Étape 1 : prestation -->
      <div v-if="step === 1">
        <h3 class="resa-title">Choisissez votre soin</h3>
        <p v-if="loadingServices" class="resa-muted">Chargement…</p>
        <p v-else-if="error" class="resa-error">{{ error }}</p>
        <div v-else class="resa-services">
          <button
            v-for="s in services"
            :key="s.id"
            class="resa-service"
            @click="selectService(s)"
          >
            <span class="resa-service-name">{{ s.name }}</span>
            <span class="resa-service-meta">{{ s.durationMinutes }} min · {{ formatPrice(s.price) }}</span>
          </button>
        </div>
      </div>

      <!-- Étape 2 : créneau -->
      <div v-else-if="step === 2">
        <button class="resa-back" @click="step = 1">← Changer de soin</button>
        <h3 class="resa-title">{{ selectedService.name }}</h3>
        <p class="resa-muted">{{ selectedService.durationMinutes }} min · {{ formatPrice(selectedService.price) }}</p>

        <label class="resa-label">Date</label>
        <input type="date" class="resa-input" v-model="date" :min="todayStr" @change="loadSlots" />

        <div class="resa-slots-wrap">
          <p v-if="loadingSlots" class="resa-muted">Recherche des disponibilités…</p>
          <p v-else-if="slotsMessage" class="resa-muted">{{ slotsMessage }}</p>
          <div v-else-if="slots.length" class="resa-slots">
            <button
              v-for="slot in slots"
              :key="slot.startTime"
              class="resa-slot"
              @click="selectSlot(slot)"
            >
              {{ formatTime(slot.startTime) }}
            </button>
          </div>
          <p v-else class="resa-muted">Aucun créneau ce jour. Essayez une autre date (Mardi au Samedi).</p>
        </div>
      </div>

      <!-- Étape 3 : coordonnées + compte -->
      <div v-else-if="step === 3">
        <button class="resa-back" @click="step = 2">← Changer de créneau</button>
        <div class="resa-summary">
          <strong>{{ selectedService.name }}</strong>
          <span>{{ formatDateTime(selectedSlot.startTime) }}</span>
          <span>{{ formatPrice(selectedService.price) }}</span>
        </div>

        <div class="resa-tabs">
          <button :class="{ active: mode === 'register' }" @click="mode = 'register'">Nouveau client</button>
          <button :class="{ active: mode === 'login' }" @click="mode = 'login'">Déjà client</button>
        </div>

        <form @submit.prevent="submit" class="resa-form">
          <template v-if="mode === 'register'">
            <div class="resa-row">
              <input class="resa-input" v-model="form.firstName" placeholder="Prénom" required />
              <input class="resa-input" v-model="form.lastName" placeholder="Nom" required />
            </div>
            <input class="resa-input" v-model="form.phone" placeholder="Téléphone" />
          </template>
          <input class="resa-input" type="email" v-model="form.email" placeholder="Email" required />
          <input class="resa-input" type="password" v-model="form.password" placeholder="Mot de passe" required />

          <p v-if="error" class="resa-error">{{ error }}</p>

          <button class="resa-submit" type="submit" :disabled="submitting">
            {{ submitting ? 'Redirection vers le paiement…' : `Réserver et payer ${formatPrice(selectedService.price)}` }}
          </button>
          <p class="resa-legal">Paiement sécurisé. Votre réservation est confirmée après règlement.</p>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { RESERVATION_API, RESERVATION_KEY } from '@/reservationConfig'

const step = ref(1)
const services = ref([])
const selectedService = ref(null)
const date = ref(todayString())
const slots = ref([])
const slotsMessage = ref('')
const selectedSlot = ref(null)
const mode = ref('register')
const form = ref({ firstName: '', lastName: '', email: '', phone: '', password: '' })

const loadingServices = ref(true)
const loadingSlots = ref(false)
const submitting = ref(false)
const error = ref('')

const todayStr = todayString()

function todayString() {
  const d = new Date()
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`
}

function formatPrice(v) {
  return new Intl.NumberFormat('fr-FR', { style: 'currency', currency: 'EUR' }).format(Number(v))
}
function formatTime(iso) {
  return new Date(iso).toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' })
}
function formatDateTime(iso) {
  return new Date(iso).toLocaleString('fr-FR', { weekday: 'long', day: 'numeric', month: 'long', hour: '2-digit', minute: '2-digit' })
}

async function callApi(path, { method = 'GET', token, body } = {}) {
  const res = await fetch(RESERVATION_API + path, {
    method,
    headers: {
      'Content-Type': 'application/json',
      'X-Api-Key': RESERVATION_KEY,
      ...(token ? { Authorization: `Bearer ${token}` } : {})
    },
    body: body ? JSON.stringify(body) : undefined
  })
  const data = await res.json().catch(() => ({}))
  if (!res.ok) throw new Error(data.error || 'Une erreur est survenue')
  return data
}

async function loadServices() {
  loadingServices.value = true
  error.value = ''
  try {
    const data = await callApi('/services')
    services.value = data.services || []
  } catch (e) {
    error.value = e.message
  } finally {
    loadingServices.value = false
  }
}

function selectService(s) {
  selectedService.value = s
  selectedSlot.value = null
  step.value = 2
  loadSlots()
}

async function loadSlots() {
  if (!selectedService.value || !date.value) return
  loadingSlots.value = true
  slotsMessage.value = ''
  slots.value = []
  try {
    const data = await callApi(`/availability?serviceId=${selectedService.value.id}&date=${date.value}`)
    slots.value = data.slots || []
    if (!slots.value.length) slotsMessage.value = data.message || ''
  } catch (e) {
    slotsMessage.value = e.message
  } finally {
    loadingSlots.value = false
  }
}

function selectSlot(slot) {
  selectedSlot.value = slot
  error.value = ''
  step.value = 3
}

async function submit() {
  submitting.value = true
  error.value = ''
  try {
    // 1. Authentification client (création de compte ou connexion)
    let token
    if (mode.value === 'register') {
      const reg = await callApi('/auth/register', {
        method: 'POST',
        body: {
          email: form.value.email,
          password: form.value.password,
          firstName: form.value.firstName,
          lastName: form.value.lastName,
          phone: form.value.phone
        }
      })
      token = reg.token
    } else {
      const log = await callApi('/auth/login', {
        method: 'POST',
        body: { email: form.value.email, password: form.value.password }
      })
      token = log.token
    }

    // 2. Création de la réservation
    const booking = await callApi('/bookings', {
      method: 'POST',
      token,
      body: { serviceId: selectedService.value.id, startTime: selectedSlot.value.startTime }
    })

    // 3. Redirection vers le paiement sécurisé Mollie
    if (booking.checkoutUrl) {
      window.location.href = booking.checkoutUrl
    } else {
      error.value = 'Réservation créée, mais le paiement est indisponible. Contactez le salon.'
      submitting.value = false
    }
  } catch (e) {
    error.value = e.message
    submitting.value = false
  }
}

onMounted(loadServices)
</script>

<style scoped>
.resa-widget {
  max-width: 640px;
  margin: 0 auto;
}

/* Étapes */
.resa-steps {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 2rem;
  flex-wrap: wrap;
}
.resa-step {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: #8a7a68;
  font-size: 0.95rem;
  font-weight: 500;
}
.resa-step span {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.5);
  color: #8a7a68;
  font-size: 0.85rem;
}
.resa-step.active { color: #2c2c2c; }
.resa-step.active span { background: #2c2c2c; color: #c6a68e; }
.resa-step.done span { background: #c6a68e; color: #fff; }

/* Carte */
.resa-card {
  background: #fff;
  border-radius: 20px;
  padding: 2.5rem;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
  text-align: left;
}
.resa-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.6rem;
  color: #2c2c2c;
  margin-bottom: 0.3rem;
}
.resa-muted { color: #888; font-size: 0.95rem; margin: 0.8rem 0; }
.resa-error { color: #c0392b; font-size: 0.95rem; margin: 0.5rem 0; }
.resa-back {
  background: none;
  border: none;
  color: #b39578;
  cursor: pointer;
  font-size: 0.9rem;
  margin-bottom: 1rem;
  padding: 0;
}

/* Prestations */
.resa-services { display: flex; flex-direction: column; gap: 0.8rem; margin-top: 1.2rem; }
.resa-service {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.1rem 1.4rem;
  border: 1px solid #ece5db;
  border-radius: 14px;
  background: #fafaf8;
  cursor: pointer;
  transition: all 0.25s ease;
  text-align: left;
}
.resa-service:hover { border-color: #c6a68e; transform: translateY(-2px); box-shadow: 0 8px 20px rgba(198, 166, 142, 0.2); }
.resa-service-name { font-weight: 600; color: #2c2c2c; }
.resa-service-meta { color: #b39578; font-weight: 500; font-size: 0.95rem; }

/* Formulaire / champs */
.resa-label { display: block; font-size: 0.9rem; color: #555; margin: 1.2rem 0 0.4rem; font-weight: 500; }
.resa-input {
  width: 100%;
  padding: 0.85rem 1rem;
  border: 1px solid #d8cdbe;
  border-radius: 12px;
  font-size: 1rem;
  color: #2c2c2c;
  outline: none;
  background: #fff;
  font-family: inherit;
}
.resa-input:focus { border-color: #c6a68e; box-shadow: 0 0 0 3px rgba(198, 166, 142, 0.15); }
.resa-row { display: flex; gap: 0.8rem; }
.resa-form { display: flex; flex-direction: column; gap: 0.8rem; margin-top: 1.4rem; }

/* Créneaux */
.resa-slots-wrap { margin-top: 1rem; min-height: 40px; }
.resa-slots { display: grid; grid-template-columns: repeat(auto-fill, minmax(80px, 1fr)); gap: 0.6rem; }
.resa-slot {
  padding: 0.7rem 0;
  border: 1px solid #d8cdbe;
  border-radius: 10px;
  background: #fff;
  color: #2c2c2c;
  cursor: pointer;
  font-size: 0.95rem;
  transition: all 0.2s ease;
}
.resa-slot:hover { background: #c6a68e; color: #fff; border-color: #c6a68e; }

/* Récap */
.resa-summary {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
  padding: 1rem 1.2rem;
  background: #faf6f0;
  border-radius: 12px;
  margin-bottom: 1.2rem;
}
.resa-summary strong { color: #2c2c2c; font-size: 1.05rem; }
.resa-summary span { color: #777; font-size: 0.95rem; text-transform: capitalize; }

/* Onglets nouveau / déjà client */
.resa-tabs { display: flex; gap: 0.5rem; margin-bottom: 0.5rem; }
.resa-tabs button {
  flex: 1;
  padding: 0.6rem;
  border: 1px solid #d8cdbe;
  background: #fff;
  border-radius: 10px;
  cursor: pointer;
  color: #8a7a68;
  font-size: 0.9rem;
  font-family: inherit;
}
.resa-tabs button.active { background: #2c2c2c; color: #c6a68e; border-color: #2c2c2c; }

/* Bouton final */
.resa-submit {
  width: 100%;
  padding: 1rem;
  background: #c6a68e;
  color: #fff;
  border: none;
  border-radius: 50px;
  font-size: 1.05rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-top: 0.5rem;
}
.resa-submit:hover:not(:disabled) { background: #b39578; transform: translateY(-2px); }
.resa-submit:disabled { opacity: 0.7; cursor: default; }
.resa-legal { text-align: center; color: #999; font-size: 0.8rem; margin-top: 0.2rem; }

@media (max-width: 600px) {
  .resa-card { padding: 1.5rem; }
  .resa-row { flex-direction: column; }
}
</style>
