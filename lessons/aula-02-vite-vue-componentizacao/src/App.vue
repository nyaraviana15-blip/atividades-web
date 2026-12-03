<script setup>
import { computed, ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import ProjectCard from './components/ProjectCard.vue'
import AppFooter from './components/AppFooter.vue'
import SuggestionForm from './components/SuggestionForm.vue'

const interesses = ref([])
const sugestoes = ref([])

const ultimaSugestao = computed(() => sugestoes.value[sugestoes.value.length - 1] ?? null)

function registrarInteresse(id) {
  if (!interesses.value.includes(id)) {
    interesses.value.push(id)
  }
}

function registrarSugestao(sugestao) {
  sugestoes.value.push(sugestao)
}
</script>

<template>
  <div class="page-shell">
    <AppHeader />

    <main>
      <section class="interest-section" aria-labelledby="interest-heading">
        <h2 id="interest-heading">Prioridades do projeto</h2>
        <p>Marque interesse nas propostas que considera importantes.</p>

        <div class="project-card-list">
          <ProjectCard
            label="Desafio do grupo"
            title="Acesso à informação"
            description="Como aproximar dados de sustentabilidade da comunidade por meio da web?"
            :interested="interesses.includes('acesso')"
            @interest="registrarInteresse('acesso')"
          />
          <ProjectCard
            label="Outra prioridade"
            title="Sustentabilidade no campus"
            description="Como incentivar práticas sustentáveis no dia a dia da comunidade escolar?"
            :interested="interesses.includes('campus')"
            @interest="registrarInteresse('campus')"
          />
        </div>
      </section>

      <section class="summary" aria-labelledby="summary-heading">
        <h2 id="summary-heading">Resumo da participação</h2>
        <p>Total de interesses: <span data-testid="interest-total">{{ interesses.length }}</span></p>
        <p>Total de sugestões: <span data-testid="suggestion-total">{{ sugestoes.length }}</span></p>

        <div class="last-suggestion">
          <h3>Última sugestão registrada</h3>
          <p v-if="!ultimaSugestao">Nenhuma sugestão registrada nesta sessão.</p>
          <p>Título: <span data-testid="suggestion-last-title">{{ ultimaSugestao?.titulo ?? '' }}</span></p>
          <p>Descrição: <span data-testid="suggestion-last-description">{{ ultimaSugestao?.descricao ?? '' }}</span></p>
        </div>
      </section>

      <SuggestionForm @sugestao="registrarSugestao" />
    </main>

    <AppFooter />
  </div>
</template>

<style scoped>
.interest-section > h2,
.summary > h2,
.last-suggestion h3 {
  color: #123d27;
}

.interest-section > p {
  line-height: 1.6;
}

.project-card-list {
  display: grid;
  gap: 16px;
}

.summary {
  margin-top: 24px;
  padding: 20px;
  background: #f4f7f5;
  border: 1px solid #d9e2dc;
}

.summary > h2,
.last-suggestion h3 {
  margin-top: 0;
}

.last-suggestion {
  margin-top: 16px;
  padding-top: 12px;
  border-top: 1px solid #d9e2dc;
}

.last-suggestion p {
  line-height: 1.5;
  overflow-wrap: anywhere;
}
</style>
