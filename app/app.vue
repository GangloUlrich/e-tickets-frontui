<template>
  <div class="page">
    <div class="card">
      <h1>Soumettre une participation</h1>

      <div v-if="success" class="alert alert-success">
        <p>Participation enregistrée avec succès.</p>
        <p v-if="success.reference">Référence : <strong>{{ success.reference }}</strong></p>
        <button type="button" class="btn btn-secondary" @click="resetForm">
          Nouvelle participation
        </button>
      </div>

      <form v-else class="form" @submit.prevent="onSubmit">
        <div class="field">
          <label for="nom_complet">Nom complet</label>
          <input
            id="nom_complet"
            v-model="form.nom_complet"
            type="text"
            maxlength="255"
            required
          >
          <p v-if="errors.nom_complet" class="field-error">{{ errors.nom_complet[0] }}</p>
        </div>

        <div class="field">
          <label for="email">Email</label>
          <input
            id="email"
            v-model="form.email"
            type="email"
            maxlength="255"
            required
          >
          <p v-if="errors.email" class="field-error">{{ errors.email[0] }}</p>
        </div>

        <div class="field">
          <label for="whatsapp">WhatsApp (format international, ex: +229 90000000)</label>
          <input
            id="whatsapp"
            v-model="form.whatsapp"
            type="tel"
            pattern="^\+[0-9][0-9\s]{6,19}$"
            required
          >
          <p v-if="errors.whatsapp" class="field-error">{{ errors.whatsapp[0] }}</p>
        </div>

        <div class="field">
          <label for="momo_number">Numéro Mobile Money</label>
          <input
            id="momo_number"
            v-model="form.momo_number"
            type="tel"
            pattern="^\+?[0-9][0-9\s]{6,19}$"
            required
          >
          <p v-if="errors.momo_number" class="field-error">{{ errors.momo_number[0] }}</p>
        </div>

        <div class="field">
          <label for="reseau_mobile">Réseau mobile</label>
          <select id="reseau_mobile" v-model="form.reseau_mobile" required>
            <option value="" disabled>Sélectionner...</option>
            <option v-for="option in reseauMobileOptions" :key="option" :value="option">
              {{ option }}
            </option>
          </select>
          <p v-if="errors.reseau_mobile" class="field-error">{{ errors.reseau_mobile[0] }}</p>
        </div>

        <div class="field">
          <label for="parcours_cohorte">Parcours / Cohorte</label>
          <select id="parcours_cohorte" v-model="form.parcours_cohorte" required>
            <option value="" disabled>Sélectionner...</option>
            <option v-for="option in parcoursOptions" :key="option" :value="option">
              {{ option }}
            </option>
          </select>
          <p v-if="parcoursError" class="field-error">{{ parcoursError }}</p>
          <p v-if="errors.parcours_cohorte" class="field-error">{{ errors.parcours_cohorte[0] }}</p>
        </div>

        <div class="field">
          <label for="ville_residence">Ville de résidence</label>
          <select id="ville_residence" v-model="form.ville_residence" required>
            <option value="" disabled>Sélectionner...</option>
            <option v-for="option in villeResidenceOptions" :key="option" :value="option">
              {{ option }}
            </option>
          </select>
          <p v-if="errors.ville_residence" class="field-error">{{ errors.ville_residence[0] }}</p>
        </div>

        <div v-if="form.ville_residence === 'Autre'" class="field">
          <label for="ville_residence_autre">Précisez votre ville</label>
          <input
            id="ville_residence_autre"
            v-model="form.ville_residence_autre"
            type="text"
            maxlength="255"
            required
          >
          <p v-if="errors.ville_residence_autre" class="field-error">{{ errors.ville_residence_autre[0] }}</p>
        </div>

        <div class="field">
          <label for="montant_participation">Montant de la participation (ex: 50000 ou 50k)</label>
          <input
            id="montant_participation"
            v-model="form.montant_participation"
            type="text"
            pattern="^[0-9]+([.,][0-9]+)?\s*[kK]?$"
            maxlength="20"
            required
          >
          <p v-if="errors.montant_participation" class="field-error">{{ errors.montant_participation[0] }}</p>
        </div>

        <div class="field">
          <label for="screenshot">Capture d'écran justificative (max 5 Mo)</label>
          <input
            id="screenshot"
            type="file"
            accept="image/*,application/pdf"
            required
            @change="onFileChange"
          >
          <p v-if="errors.screenshot" class="field-error">{{ errors.screenshot[0] }}</p>
        </div>

        <p v-if="submitError" class="alert alert-error">{{ submitError }}</p>

        <button type="submit" class="btn btn-primary" :disabled="submitting">
          {{ submitting ? 'Envoi en cours...' : 'Soumettre' }}
        </button>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
const config = useRuntimeConfig()
const apiBase = config.public.apiBase as string

const reseauMobileOptions = ['MTN', 'MOOV', 'CELTIIS']

const villeResidenceOptions = [
  'Cotonou',
  'Abomey-Calavi',
  'Porto-Novo',
  'Parakou',
  'Natitingou',
  'Kigali',
  'Autre'
]

const fallbackParcoursOptions = [
  'BOURSIER licence cohorte 1',
  'BOURSIER licence cohorte 2',
  'BOURSIER licence cohorte 3',
  'BOURSIER licence cohorte 4',
  'BOURSIER licence cohorte 5',
  'Programme entrepreneurial 1',
  'Programme entrepreneurial 2',
  'Programme entrepreneurial 3',
  'Programme entrepreneurial 4',
  'Programme entrepreneurial 5'
]

const parcoursOptions = ref<string[]>([...fallbackParcoursOptions])
const parcoursError = ref('')

const emptyForm = () => ({
  nom_complet: '',
  email: '',
  whatsapp: '',
  momo_number: '',
  reseau_mobile: '',
  parcours_cohorte: '',
  ville_residence: '',
  ville_residence_autre: '',
  montant_participation: ''
})

const form = reactive(emptyForm())
const screenshotFile = ref<File | null>(null)
const errors = ref<Record<string, string[]>>({})
const submitError = ref('')
const submitting = ref(false)
const success = ref<{ reference: string | null } | null>(null)

onMounted(async () => {
  try {
    const res = await $fetch<{ data: { id: string | null, name: string, code: string }[] }>(
      `${apiBase}/parcours`
    )
    if (res?.data?.length) {
      parcoursOptions.value = res.data.map(p => p.name)
    }
  } catch {
    parcoursError.value = 'Impossible de charger la liste des parcours depuis le serveur, liste par défaut affichée.'
  }
})

function onFileChange(event: Event) {
  const input = event.target as HTMLInputElement
  screenshotFile.value = input.files?.[0] ?? null
}

function resetForm() {
  Object.assign(form, emptyForm())
  screenshotFile.value = null
  errors.value = {}
  submitError.value = ''
  success.value = null
}

async function onSubmit() {
  errors.value = {}
  submitError.value = ''

  if (!screenshotFile.value) {
    errors.value.screenshot = ['La capture d\'écran est requise.']
    return
  }

  const formData = new FormData()
  formData.append('nom_complet', form.nom_complet)
  formData.append('email', form.email)
  formData.append('whatsapp', form.whatsapp)
  formData.append('momo_number', form.momo_number)
  formData.append('reseau_mobile', form.reseau_mobile)
  formData.append('parcours_cohorte', form.parcours_cohorte)
  formData.append('ville_residence', form.ville_residence)
  if (form.ville_residence === 'Autre') {
    formData.append('ville_residence_autre', form.ville_residence_autre)
  }
  formData.append('montant_participation', form.montant_participation)
  formData.append('screenshot', screenshotFile.value)

  submitting.value = true
  try {
    const res = await $fetch<{ data: { reference: string | null } }>(
      `${apiBase}/participations`,
      { method: 'POST', body: formData }
    )
    success.value = res.data
  } catch (error: any) {
    if (error?.response?.status === 422 && error?.data?.errors) {
      errors.value = error.data.errors
      submitError.value = error.data.message || 'Veuillez corriger les erreurs du formulaire.'
    } else {
      submitError.value = 'Une erreur est survenue lors de l\'envoi. Veuillez réessayer.'
    }
  } finally {
    submitting.value = false
  }
}
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
  background: #f4f5f7;
}

.page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  padding: 2.5rem 1rem;
}

.card {
  width: 100%;
  max-width: 560px;
  background: #fff;
  border-radius: 12px;
  padding: 2rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}

h1 {
  margin: 0 0 1.5rem;
  font-size: 1.4rem;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #222;
}

input,
select {
  padding: 0.55rem 0.65rem;
  border: 1px solid #d0d3d9;
  border-radius: 8px;
  font-size: 0.95rem;
  background: #fff;
}

input:focus,
select:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
}

.field-error {
  margin: 0;
  color: #dc2626;
  font-size: 0.8rem;
}

.btn {
  border: none;
  border-radius: 8px;
  padding: 0.65rem 1rem;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
}

.btn-primary {
  background: #2563eb;
  color: #fff;
}

.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-secondary {
  background: #e5e7eb;
  color: #111;
  margin-top: 0.75rem;
}

.alert {
  border-radius: 8px;
  padding: 0.85rem 1rem;
  font-size: 0.9rem;
}

.alert-success {
  background: #ecfdf5;
  color: #047857;
  border: 1px solid #a7f3d0;
}

.alert-error {
  background: #fef2f2;
  color: #b91c1c;
  border: 1px solid #fecaca;
  margin: 0;
}
</style>
