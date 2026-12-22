# calculadora-trabalhista — Cálculo de pagamentos

Calculadora web em Vue 3 para apurar o valor líquido de pagamentos em três cenários: RPA, RPA com IRRF e CLT. Os resultados são calculados em tempo real conforme os valores são digitados, com formatação em reais (pt-BR).

## Cálculos

| Tabela | Entradas | Resultado |
|---|---|---|
| **RPA** | valor bruto, percentual de desconto | líquido = bruto − percentual |
| **RPA com IRRF** | valor bruto, desconto INSS, desconto IRRF | líquido = bruto − INSS − IRRF |
| **CLT** | valor bruto, desconto INSS, desconto IRRF, nº de dependentes, valor por dependente | líquido = bruto − INSS − IRRF + (dependentes × valor por dependente) |

> Os descontos de INSS e IRRF são informados manualmente — a calculadora apura o líquido a partir deles, sem aplicar tabelas oficiais automaticamente.

## Stack

- Vue 3 (Composition API, `<script setup>`)
- Vite

## Como rodar

```bash
npm install
npm run dev
```

## Autor

Renan Jansen — [portfólio](https://renanjansen.netlify.app) · [LinkedIn](https://www.linkedin.com/in/renan-jansen-760808191)
