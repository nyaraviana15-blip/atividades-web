<script setup>
import { ref, computed } from 'vue'

const LIMITES = {
  titulo: { min: 5, max: 60 },
  descricao: { min: 15, max: 300 },
}

const titulo = ref('')
const descricao = ref('')
const erroTitulo = ref('')
const erroDescricao = ref('')
const sucesso = ref('')

const tituloNormalizado = computed(() => titulo.value.trim())
const descricaoNormalizada = computed(() => descricao.value.trim())

const emit = defineEmits(['sugestao'])

function validarTitulo() {
  const tamanho = tituloNormalizado.value.length

  if (tamanho === 0) {
    return 'Informe o título da sugestão.'
  }

  if (tamanho < LIMITES.titulo.min || tamanho > LIMITES.titulo.max) {
    return `O título deve ter entre ${LIMITES.titulo.min} e ${LIMITES.titulo.max} caracteres.`
  }

  return ''
}

function validarDescricao() {
  const tamanho = descricaoNormalizada.value.length

  if (tamanho === 0) {
    return 'Informe a descrição da sugestão.'
  }

  if (tamanho < LIMITES.descricao.min || tamanho > LIMITES.descricao.max) {
    return `A descrição deve ter entre ${LIMITES.descricao.min} e ${LIMITES.descricao.max} caracteres.`
  }

  return ''
}

function registrarSugestao() {
  sucesso.value = ''
  erroTitulo.value = validarTitulo()
  erroDescricao.value = validarDescricao()

  if (erroTitulo.value || erroDescricao.value) {
    return
  }

  emit('sugestao', {
    titulo: tituloNormalizado.value,
    descricao: descricaoNormalizada.value,
  })

  titulo.value = ''
  descricao.value = ''
  sucesso.value = 'Sugestão registrada com sucesso nesta sessão.'
}

function editarTitulo() {
  erroTitulo.value = ''
  sucesso.value = ''
}

function editarDescricao() {
  erroDescricao.value = ''
  sucesso.value = ''
}

function limparFormulario() {
  titulo.value = ''
  descricao.value = ''
  erroTitulo.value = ''
  erroDescricao.value = ''
  sucesso.value = ''
}
</script>

<template>
  <section class="suggestion-section" aria-labelledby="suggestion-heading">
    <h2 id="suggestion-heading">Envie uma sugestão para o projeto</h2>
    <p class="intro">Descreva uma melhoria relacionada à sustentabilidade na comunidade escolar.</p>

    <form data-testid="suggestion-form" @submit.prevent="registrarSugestao">
      <div class="field">
        <label for="sug-titulo">Título</label>
        <p id="title-help" class="help">
          Obrigatório: de {{ LIMITES.titulo.min }} a {{ LIMITES.titulo.max }} caracteres.
        </p>
        <input
          id="sug-titulo"
          v-model="titulo"
          data-testid="title-input"
          type="text"
          aria-required="true"
          :aria-invalid="erroTitulo ? 'true' : undefined"
          :aria-describedby="erroTitulo ? 'title-help sug-erro-titulo' : 'title-help'"
          @input="editarTitulo"
        />
        <p
          v-if="erroTitulo"
          id="sug-erro-titulo"
          class="error"
          data-testid="title-error"
          role="alert"
        >
          {{ erroTitulo }}
        </p>
      </div>

      <div class="field">
        <label for="sug-descricao">Descrição</label>
        <p id="description-help" class="help">
          Obrigatória: de {{ LIMITES.descricao.min }} a {{ LIMITES.descricao.max }} caracteres.
        </p>
        <textarea
          id="sug-descricao"
          v-model="descricao"
          data-testid="description-input"
          rows="4"
          aria-required="true"
          :aria-invalid="erroDescricao ? 'true' : undefined"
          :aria-describedby="erroDescricao ? 'description-help sug-erro-descricao' : 'description-help'"
          @input="editarDescricao"
        />
        <p
          v-if="erroDescricao"
          id="sug-erro-descricao"
          class="error"
          data-testid="description-error"
          role="alert"
        >
          {{ erroDescricao }}
        </p>
      </div>

      <div class="actions">
        <button data-testid="submit-suggestion" type="submit">Registrar sugestão</button>
        <button data-testid="clear-suggestion" type="button" class="secondary" @click="limparFormulario">
          Limpar
        </button>
      </div>

      <p v-if="sucesso" class="success" data-testid="suggestion-success" role="status">
        {{ sucesso }}
      </p>
    </form>
  </section>
</template>

<style scoped>
.suggestion-section {
  margin-top: 24px;
  padding: 24px;
  background: #f4f7f5;
  border-left: 8px solid #1f8f3a;
}

h2 {
  margin-top: 0;
  color: #123d27;
}

.intro {
  line-height: 1.6;
}

.field {
  margin-top: 18px;
}

label {
  display: block;
  margin-bottom: 6px;
  font-weight: 700;
}

.help {
  margin: 0 0 8px;
  color: #46534b;
  font-size: 0.9rem;
}

input,
textarea {
  display: block;
  width: 100%;
  padding: 10px 12px;
  color: #1f2933;
  font: inherit;
  background: #ffffff;
  border: 1px solid #718078;
  border-radius: 4px;
}

textarea {
  resize: vertical;
}

input:focus-visible,
textarea:focus-visible {
  outline: 3px solid #1f8f3a;
  outline-offset: 2px;
}

.error {
  margin: 8px 0 0;
  color: #a32121;
  font-weight: 700;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 20px;
}

button {
  padding: 12px 18px;
  color: #ffffff;
  font: inherit;
  font-weight: 700;
  background: #005c2e;
  border: 0;
  border-radius: 4px;
}

button:hover {
  background: #004522;
}

button:focus-visible {
  outline: 3px solid #f3c623;
  outline-offset: 3px;
}

button.secondary {
  color: #123d27;
  background: #e4ece6;
  border: 1px solid #718078;
}

button.secondary:hover {
  background: #d3e1d7;
}

.success {
  margin: 16px 0 0;
  color: #145c2e;
  font-weight: 700;
}
</style>
