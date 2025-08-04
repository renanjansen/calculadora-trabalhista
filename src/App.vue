<template>
  <div class="app">
    <h1>Cálculo de Pagamentos</h1>

    <section>
      <h2>Tabela 1 - RPA</h2>
      <label>
        Valor bruto:
        <input type="number" v-model.number="rpaValor" placeholder="0" />
      </label>
      <label>
        Percentual (%):
        <input type="number" v-model.number="rpaPercentual" placeholder="0" />
      </label>
      <p><strong>Liquido:</strong> {{ formatNumber(rpaLiquido) }}</p>
    </section>

    <section>
      <h2>Tabela 2 - RPA com IRRF</h2>
      <label>
        Valor bruto:
        <input type="number" v-model.number="rpaIrValor" placeholder="0" />
      </label>
      <label>
        Desconto INSS:
        <input type="number" v-model.number="rpaIrDescInss" placeholder="0" />
      </label>
      <label>
        Desconto IRRF:
        <input type="number" v-model.number="rpaIrDescIrrf" placeholder="0" />
      </label>
      <p><strong>Liquido:</strong> {{ formatNumber(rpaIrLiquido) }}</p>
    </section>

    <section>
      <h2>Tabela 3 - CLT</h2>
      <label>
        Valor bruto:
        <input type="number" v-model.number="cltValor" placeholder="0" />
      </label>
      <label>
        Desconto INSS:
        <input type="number" v-model.number="cltDescInss" placeholder="0" />
      </label>
      <label>
        Desconto IRRF:
        <input type="number" v-model.number="cltDescIrrf" placeholder="0" />
      </label>
      <label>
        Dependentes:
        <input type="number" v-model.number="cltDependentes" placeholder="0" />
      </label>
      <label>
        Valor por dependente:
        <input type="number" v-model.number="cltValorDependentes" placeholder="0" />
      </label>
      <p><strong>Liquido:</strong> {{ formatNumber(cltLiquido) }}</p>
    </section>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Tabela 1 - RPA
const rpaValor = ref(0)
const rpaPercentual = ref(0)

// Tabela 2 - RPA com IRRF
const rpaIrValor = ref(0)
const rpaIrDescInss = ref(0)
const rpaIrDescIrrf = ref(0)

// Tabela 3 - CLT
const cltValor = ref(0)
const cltDescInss = ref(0)
const cltDescIrrf = ref(0)
const cltDependentes = ref(0)
const cltValorDependentes = ref(0)

// Computed Properties
const rpaLiquido = computed(() => {
  const valor = Number(rpaValor.value) || 0
  const percentual = Number(rpaPercentual.value) || 0
  return valor - (valor * (percentual / 100))
})

const rpaIrLiquido = computed(() => {
  const valor = Number(rpaIrValor.value) || 0
  const descInss = Number(rpaIrDescInss.value) || 0
  const descIrrf = Number(rpaIrDescIrrf.value) || 0
  return valor - descInss - descIrrf
})

const cltLiquido = computed(() => {
  const valor = Number(cltValor.value) || 0
  const descInss = Number(cltDescInss.value) || 0
  const descIrrf = Number(cltDescIrrf.value) || 0
  const dependentes = Number(cltDependentes.value) || 0
  const valorDependentes = Number(cltValorDependentes.value) || 0
  const descontoDependentes = dependentes * valorDependentes
  return valor - descInss - descIrrf + descontoDependentes
})

// Formatador BRL
const formatter = new Intl.NumberFormat('pt-BR', {
  minimumFractionDigits: 2,
  maximumFractionDigits: 2,
})

function formatNumber(value) {
  if (value == null || isNaN(value)) return '0,00'
  return formatter.format(value)
}
</script>

<style scoped>
.app {
  max-width: 800px;
  margin: auto;
  padding: 2rem;
  font-family: Arial, sans-serif;
}
section {
  margin-bottom: 2rem;
  border: 1px solid #ccc;
  padding: 1rem;
  border-radius: 8px;
}
label {
  display: block;
  margin: 0.5rem 0;
  font-weight: 600;
}
input {
  margin-left: 0.5rem;
  padding: 0.3rem 0.5rem;
  font-size: 1rem;
  width: 150px;
}
</style>