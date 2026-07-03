<template>
  <div class="resa-widget">
    <!-- Étapes -->
    <div class="resa-steps">
      <span :class="{ active: step >= 1, done: step > 1 }">1. Prestation</span>
      <span :class="{ active: step >= 2, done: step > 2 }">2. Créneau</span>
      <span :class="{ active: step >= 3, done: step > 3 }">3. Coordonnées</span>
      <span :class="{ active: step >= 4 }">4. Confirmation</span>
    </div>

    <p v-if="error" class="resa-error">{{ error }}</p>

    <!-- Étape 1 : choix de la prestation -->
    <section v-if="step === 1" class="resa-panel">
      <h3>Choisissez votre prestation</h3>
      <p v-if="loading" class="resa-muted">Chargement des prestations…</p>
      <div v-else class="resa-services">
        <button
          v-for="service in services"
          :key="service.id"
          class="resa-service-card"
          @click="selectService(service)">
          <span class="resa-service-name">{{ service.name }}</span>
          <span v-if="service.description" class="resa-service-desc">{{ service.description }}</span>
          <span class="resa-service-meta">
            <span>{{ service.durationMinutes }} min</span>
            <span>{{ formatPrice(service.price) }}</span>
          </span>
        </button>
        <p v-if="!services.length" class="resa-muted">Aucune prestation disponible pour le moment.</p>
      </div>
    </section>

    <!-- Étape 2 : date + créneau -->
    <section v-else-if="step === 2" class="resa-panel">
      <button class="resa-back" @click="step = 1">← Prestations</button>
      <h3>{{ selectedService.name }}</h3>
      <label class="resa-field">
        <span>Date du rendez-vous</span>
        <input type="date" v-model="selectedDate" :min="today" @change="loadAvailability" />
      </label>

      <p v-if="loading" class="resa-muted">Recherche des créneaux…</p>
      <p v-else-if="availabilityMessage" class="resa-muted">{{ availabilityMessage }}</p>
      <div v-else-if="slots.length" class="resa-slots">
        <button
          v-for="slot in slots"
          :key="slot.startTime"
          class="resa-slot"
          :class="{ selected: selectedSlot === slot.startTime }"
          @click="selectSlot(slot)">
          {{ formatTime(slot.startTime) }}
        </button>
      </div>
      <p v-else-if="selectedDate" class="resa-muted">Aucun créneau libre ce jour-là. Essayez une autre date.</p>
    </section>

    <!-- Étape 3 : compte client -->
    <section v-else-if="step === 3" class="resa-panel">
      <button class="resa-back" @click="step = 2">← Créneaux</button>
      <h3>Vos coordonnées</h3>
      <p class="resa-recap">
        {{ selectedService.name }} · {{ formatDateTime(selectedSlot) }}
      </p>

      <div class="resa-tabs">
        <button :class="{ active: authMode === 'login' }" @click="authMode = 'login'">J'ai un compte</button>
        <button :class="{ active: authMode === 'register' }" @click="authMode = 'register'">Créer un compte</button>
      </div>

      <form class="resa-form" @submit.prevent="submitAuthAndBook">
        <template v-if="authMode === 'register'">
          <div class="resa-row">
            <label class="resa-field">
              <span>Prénom</span>
              <input v-model="form.firstName" type="text" required />
            </label>
            <label class="resa-field">
              <span>Nom</span>
              <input v-model="form.lastName" type="text" required />
            </label>
          </div>
          <label class="resa-field">
            <span>Téléphone</span>
            <input v-model="form.phone" type="tel" />
          </label>
        </template>

        <label class="resa-field">
          <span>Email</span>
          <input v-model="form.email" type="email" required />
        </label>
        <label class="resa-field">
          <span>Mot de passe</span>
          <input v-model="form.password" type="password" required minlength="6" />
        </label>

        <button type="submit" class="resa-submit" :disabled="loading">
          {{ loading ? 'Traitement…' : 'Confirmer la réservation' }}
        </button>
      </form>
    </section>

    <!-- Étape 4 : confirmation -->
    <section v-else-if="step === 4" class="resa-panel resa-confirm">
      <div class="resa-check">✓</div>
      <h3>Réservation enregistrée&nbsp;!</h3>
      <p class="resa-recap">
        {{ selectedService.name }}<br />
        {{ formatDateTime(selectedSlot) }}
      </p>
      <p v-if="checkoutUrl" class="resa-muted">
        Dernière étape : réglez votre acompte pour confirmer définitivement le rendez-vous.
      </p>
      <a v-if="checkoutUrl" :href="checkoutUrl" class="resa-submit resa-pay">Procéder au paiement</a>
      <button class="resa-back center" @click="reset">Nouvelle réservation</button>
    </section>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// Configuration : API publique de réservation. Renseignez la clé publique (pk_)
// du salon dans un fichier .env (VITE_RESA_API_KEY). Voir .env.example.
const API_BASE = import.meta.env.VITE_RESA_API_BASE || 'https://resa.abdel-rahim-khababa.com/api'
const API_KEY = import.meta.env.VITE_RESA_API_KEY || ''

const TOKEN_KEY = 'eden_resa_token'

const step = ref(1)
const loading = ref(false)
const error = ref('')

const services = ref([])
const selectedService = ref(null)

const today = new Date().toISOString().slice(0, 10)
const selectedDate = ref('')
const slots = ref([])
const availabilityMessage = ref('')
const selectedSlot = ref('')

const authMode = ref('login')
const form = ref({ firstName: '', lastName: '', phone: '', email: '', password: '' })
const checkoutUrl = ref('')

// --- Appels API ---
async function api(path, { method = 'GET', body, auth = false } = {}) {
  const headers = { 'X-Api-Key': API_KEY }
  if (body) headers['Content-Type'] = 'application/json'
  if (auth) {
    const token = localStorage.getItem(TOKEN_KEY)
    if (token) headers['Authorization'] = `Bearer ${token}`
  }
  const res = await fetch(`${API_BASE}/public${path}`, {
    method,
    headers,
    body: body ? JSON.stringify(body) : undefined
  })
  const data = await res.json().catch(() => ({}))
  if (!res.ok) throw new Error(data.error || 'Une erreur est survenue')
  return data
}

async function loadServices() {
  loading.value = true
  error.value = ''
  try {
    const data = await api('/services')
    services.value = data.services || []
  } catch (e) {
    error.value = e.message
  } finally {
    loading.value = false
  }
}

function selectService(service) {
  selectedService.value = service
  selectedDate.value = ''
  slots.value = []
  availabilityMessage.value = ''
  selectedSlot.value = ''
  step.value = 2
}

async function loadAvailability() {
  if (!selectedDate.value) return
  loading.value = true
  error.value = ''
  slots.value = []
  availabilityMessage.value = ''
  try {
    const params = new URLSearchParams({
      serviceId: selectedService.value.id,
      date: selectedDate.value
    })
    const data = await api(`/availability?${params.toString()}`)
    slots.value = data.slots || []
    if (data.message) availabilityMessage.value = data.message
  } catch (e) {
    error.value = e.message
  } finally {
    loading.value = false
  }
}

function selectSlot(slot) {
  selectedSlot.value = slot.startTime
  // Si le client est déjà connecté, on saute l'étape coordonnées côté saisie.
  step.value = 3
}

async function submitAuthAndBook() {
  loading.value = true
  error.value = ''
  try {
    // 1. Authentifie (ou crée) le compte client, sauf s'il a déjà un token valide.
    if (!localStorage.getItem(TOKEN_KEY)) {
      const path = authMode.value === 'register' ? '/auth/register' : '/auth/login'
      const payload = authMode.value === 'register'
        ? { ...form.value }
        : { email: form.value.email, password: form.value.password }
      const auth = await api(path, { method: 'POST', body: payload })
      localStorage.setItem(TOKEN_KEY, auth.token)
    }

    // 2. Crée la réservation (sans préférence de praticien).
    const data = await api('/bookings', {
      method: 'POST',
      auth: true,
      body: { serviceId: selectedService.value.id, startTime: selectedSlot.value }
    })
    checkoutUrl.value = data.checkoutUrl || ''
    step.value = 4
  } catch (e) {
    // Token expiré/invalide : on repart d'une auth propre.
    if (/token/i.test(e.message)) localStorage.removeItem(TOKEN_KEY)
    error.value = e.message
  } finally {
    loading.value = false
  }
}

function reset() {
  step.value = 1
  selectedService.value = null
  selectedDate.value = ''
  slots.value = []
  selectedSlot.value = ''
  checkoutUrl.value = ''
  error.value = ''
  form.value = { firstName: '', lastName: '', phone: '', email: '', password: '' }
}

// --- Formatage ---
function formatPrice(price) {
  return new Intl.NumberFormat('fr-FR', { style: 'currency', currency: 'EUR' }).format(price)
}
function formatTime(iso) {
  return new Date(iso).toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' })
}
function formatDateTime(iso) {
  return new Date(iso).toLocaleString('fr-FR', {
    weekday: 'long', day: 'numeric', month: 'long', hour: '2-digit', minute: '2-digit'
  })
}

onMounted(loadServices)
</script>

<style scoped>
.resa-widget {
  max-width: 900px;
  margin: 0 auto;
  background: #fff;
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.2);
  padding: 2.5rem;
  font-family: 'Inter', sans-serif;
  color: #2c2c2c;
}

/* Fil d'étapes */
.resa-steps {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem 1.25rem;
  justify-content: center;
  margin-bottom: 2rem;
  font-size: 0.85rem;
  color: #b0a08e;
}
.resa-steps .active { color: #2c2c2c; font-weight: 600; }
.resa-steps .done { color: #c6a68e; }

.resa-panel h3 {
  font-family: 'Playfair Display', serif;
  font-size: 1.5rem;
  margin-bottom: 1.25rem;
  text-align: center;
}

.resa-error {
  background: #fbeaea;
  color: #a13b3b;
  padding: 0.75rem 1rem;
  border-radius: 10px;
  text-align: center;
  margin-bottom: 1.25rem;
}
.resa-muted { color: #8a8073; text-align: center; padding: 1rem 0; }

/* Prestations */
.resa-services { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 1rem; }
.resa-service-card {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  text-align: left;
  padding: 1.25rem;
  border: 1px solid #e6ddd1;
  border-radius: 14px;
  background: #faf7f2;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s, border-color 0.2s;
}
.resa-service-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 24px rgba(198, 166, 142, 0.35);
  border-color: #c6a68e;
}
.resa-service-name { font-weight: 600; font-size: 1.05rem; }
.resa-service-desc { font-size: 0.85rem; color: #8a8073; }
.resa-service-meta { display: flex; justify-content: space-between; font-size: 0.9rem; color: #c6a68e; font-weight: 600; margin-top: 0.3rem; }

/* Champs */
.resa-field { display: flex; flex-direction: column; gap: 0.35rem; margin-bottom: 1rem; font-size: 0.9rem; }
.resa-field span { font-weight: 500; }
.resa-field input {
  padding: 0.7rem 0.9rem;
  border: 1px solid #e6ddd1;
  border-radius: 10px;
  font-size: 1rem;
  font-family: inherit;
}
.resa-field input:focus { outline: none; border-color: #c6a68e; }
.resa-row { display: flex; gap: 1rem; }
.resa-row .resa-field { flex: 1; }

/* Créneaux */
.resa-slots { display: grid; grid-template-columns: repeat(auto-fill, minmax(90px, 1fr)); gap: 0.6rem; margin-top: 0.5rem; }
.resa-slot {
  padding: 0.7rem 0;
  border: 1px solid #e6ddd1;
  border-radius: 10px;
  background: #faf7f2;
  cursor: pointer;
  font-size: 0.95rem;
  transition: all 0.15s;
}
.resa-slot:hover { border-color: #c6a68e; }
.resa-slot.selected { background: #c6a68e; color: #fff; border-color: #c6a68e; }

/* Onglets auth */
.resa-tabs { display: flex; gap: 0.5rem; margin-bottom: 1.25rem; }
.resa-tabs button {
  flex: 1;
  padding: 0.7rem;
  border: 1px solid #e6ddd1;
  background: #faf7f2;
  border-radius: 10px;
  cursor: pointer;
  font-family: inherit;
}
.resa-tabs button.active { background: #2c2c2c; color: #c6a68e; border-color: #2c2c2c; }

.resa-recap { text-align: center; color: #8a8073; margin-bottom: 1.5rem; line-height: 1.5; }

/* Boutons */
.resa-submit {
  display: inline-block;
  width: 100%;
  text-align: center;
  padding: 0.9rem;
  background: linear-gradient(135deg, #c6a68e 0%, #b0906f 100%);
  color: #fff;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  text-decoration: none;
  transition: opacity 0.2s;
}
.resa-submit:hover { opacity: 0.9; }
.resa-submit:disabled { opacity: 0.6; cursor: not-allowed; }
.resa-pay { margin-top: 1rem; }

.resa-back {
  background: none;
  border: none;
  color: #c6a68e;
  cursor: pointer;
  font-size: 0.9rem;
  margin-bottom: 1rem;
  padding: 0;
}
.resa-back.center { display: block; margin: 1.5rem auto 0; }

/* Confirmation */
.resa-confirm { text-align: center; }
.resa-check {
  width: 64px;
  height: 64px;
  margin: 0 auto 1rem;
  border-radius: 50%;
  background: #c6a68e;
  color: #fff;
  font-size: 2rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

@media (max-width: 600px) {
  .resa-widget { padding: 1.5rem; }
  .resa-row { flex-direction: column; gap: 0; }
}
</style>
