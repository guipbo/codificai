# Guia da Participante — Role Play: Pitch de Financiamento

## O que é essa dinâmica?

Você e sua equipe vão apresentar o projeto para um executivo real. Ele tem dinheiro para investir ou orçamento para aprovar — e não tem obrigação de facilitar. O objetivo é convencê-lo de que o projeto vale o investimento.

Não é uma apresentação acadêmica. É uma negociação.

---

## Escolha a sua modalidade antes de começar

Antes da apresentação, a equipe deve decidir **uma das duas modalidades** e comunicar ao avaliador.

---

## Modalidade A — Vocês são uma Startup

### O cenário

Vocês identificaram um problema de mercado, construíram um MVP e agora buscam um **aporte financeiro (seed)** de um investidor para crescer. Em troca, o investidor recebe uma participação na empresa.

### O que preparar

#### Sobre o problema e o mercado
- Qual dor real o produto resolve e quem sofre com ela hoje?
- Qual o tamanho do mercado? (pesquise TAM, SAM e SOM — veja o glossário no final)
- Você já conversou com clientes potenciais? O que eles disseram?

#### Sobre a solução e o diferencial
- O que o produto faz, em uma frase que qualquer pessoa entenda?
- O que impede um concorrente maior de copiar isso em 6 meses?
- Por que agora? Por que esse mercado está maduro para essa solução hoje?

#### Sobre o modelo de negócio
- O produto é B2C (vende para pessoas físicas) ou B2B (vende para empresas)?
- Como o produto gera receita? (assinatura mensal, comissão por transação, licença, freemium com upgrade pago?)
- Qual o preço por cliente e quanto tempo, em média, um cliente fica pagando? (LTV)
- Quanto custa, em média, conquistar um novo cliente? (CAC)

#### Sobre o plano da empresa
- **Fase 1 — Validação (0 a 6 meses):** O que será feito com o dinheiro? Quantos clientes piloto serão conquistados?
- **Fase 2 — Crescimento (6 a 18 meses):** Como a base de clientes vai crescer? Qual time precisa ser contratado?
- **Fase 3 — Expansão (18 a 36 meses):** Novos mercados, novos produtos ou expansão geográfica? Quando a empresa para de queimar caixa?

#### O pedido (o mais importante)
- Quanto estão pedindo? (o valor do aporte)
- Para onde vai cada real? (ex: 40% para produto, 30% para marketing, 30% para time)
- Qual participação da empresa (equity) estão oferecendo em troca?
- Qual o valor total estimado da empresa hoje (valuation pré-money) e como chegaram nesse número?

#### Sobre o time
- Quem são as fundadoras e o que cada uma traz de essencial para o projeto?
- Por que esse time específico é o certo para resolver esse problema?

---

### Estrutura sugerida de apresentação — Modalidade A

| Bloco | Tempo sugerido |
|---|---|
| Abertura: o problema (storytelling) | 1 min |
| Tamanho do mercado | 1 min |
| A solução e o diferencial | 2 min |
| Modelo de negócio e números | 2 min |
| Plano de desenvolvimento da empresa | 2 min |
| O pedido (quanto, para quê, quanto de equity) | 1 min |
| O time | 1 min |
| **Total de apresentação** | **10 min** |

---

## Modalidade B — Vocês são uma equipe interna de uma empresa

### O cenário

Vocês são colaboradoras de uma empresa que identificaram um problema — interno ou de mercado — e querem aprovação do **Comitê Executivo** para desenvolver o projeto dentro da organização, com orçamento e time dedicados.

Nessa modalidade, a venda acontece em **duas etapas separadas**:

---

### Etapa 1 — Pitch Executivo (para o C-level: CEO, CFO, COO)

O foco aqui é **negócio, dinheiro e estratégia**. O executivo não quer saber de tecnologia — quer saber se o projeto vale o investimento.

**O que preparar para essa etapa:**

- **O problema de negócio:** Qual ineficiência, risco ou oportunidade o projeto endereça? Qual o custo atual desse problema para a empresa em reais, horas ou risco?
- **A solução em linguagem de negócio:** O que o sistema faz, traduzido em impacto financeiro ou operacional. Sem jargão técnico.
- **Make vs. Buy:** Por que desenvolver internamente em vez de comprar uma solução pronta? Apresente a comparação de custo e justifique.
- **Análise financeira:**
  - Custo total do projeto (desenvolvimento + infraestrutura + manutenção anual).
  - Economia ou receita gerada após implantação.
  - Payback: em quantos meses o projeto se paga?
  - ROI projetado para 3 anos.
- **O pedido:** Orçamento total solicitado, destinação por categoria (infra, desenvolvimento, treinamento) e recursos internos alocados.
- **Riscos principais e mitigações:** Os 3 maiores riscos do projeto e o plano para cada um.

---

### Etapa 2 — Pitch Técnico (para o CTO / Comitê de Tecnologia)

O foco aqui é **como o projeto será construído e por quê**. O avaliador técnico quer segurança de que a equipe tem maturidade de engenharia para entregar.

**O que preparar para essa etapa:**

- **Arquitetura da solução:** Apresente o diagrama de arquitetura e explique cada componente. Justifique o padrão arquitetural escolhido.
- **Escolha de tecnologias:** Por que essa linguagem, esse framework, esse banco de dados? Quais alternativas foram descartadas e por quê?
- **Integração com sistemas legados:** Como o novo sistema se conecta ao que já existe na empresa? Quais os riscos de integração?
- **Segurança e conformidade:** Como a solução trata dados sensíveis? Quais controles de segurança estão implementados? Como está em conformidade com LGPD?
- **Plano de testes e qualidade:** Quais testes foram implementados? Como a equipe garante que o software funciona antes de ir para produção?
- **Containerização e deploy:** Como o sistema sobe em produção? Qual a estratégia de rollout para os usuários finais?
- **Plano de continuidade:** O que acontece depois do MVP? Qual o roadmap técnico das próximas versões?
- **Metodologia de entrega:** Qual framework ágil foi adotado e por quê? Como o time se organiza para entregar?

---

### Estrutura sugerida de apresentação — Modalidade B

**Etapa 1 — Pitch Executivo**

| Bloco | Tempo sugerido |
|---|---|
| O problema de negócio e seu custo atual | 2 min |
| A solução e o Make vs. Buy | 2 min |
| Análise financeira (ROI, payback) | 2 min |
| Riscos e o pedido | 2 min |
| Perguntas do executivo | 7 min |
| **Total** | **~15 min** |

**Etapa 2 — Pitch Técnico**

| Bloco | Tempo sugerido |
|---|---|
| Arquitetura e decisões técnicas | 3 min |
| Segurança, testes e containerização | 3 min |
| Plano de entrega e continuidade | 2 min |
| Perguntas do avaliador técnico | 7 min |
| **Total** | **~15 min** |

---

## Dicas para as duas modalidades

- **Traduzam tecnologia em dinheiro.** "Reduzimos o processamento em 70%" precisa virar "isso representa uma economia de R$ X por mês."
- **Antecipem as perguntas difíceis.** Se vocês mesmas não acreditam em algum número, o avaliador vai perceber.
- **"Não sei, mas posso descobrir" é melhor que inventar.** Use com moderação — muitos "não sei" desqualificam.
- **O time inteiro deve dominar o conteúdo.** O avaliador pode direcionar perguntas a qualquer pessoa da equipe.
- **Tenham os dados-fonte prontos.** Se questionadas sobre uma métrica, saibam de onde ela veio.

---

## Glossário rápido

| Termo | Significado |
|---|---|
| **TAM** | Total Addressable Market — tamanho total do mercado se todo mundo comprasse |
| **SAM** | Serviceable Addressable Market — a fatia do TAM que vocês conseguem alcançar |
| **SOM** | Serviceable Obtainable Market — a fatia realista que vocês podem conquistar inicialmente |
| **LTV** | Lifetime Value — receita total gerada por um cliente durante toda a relação |
| **CAC** | Customer Acquisition Cost — custo médio para conquistar um cliente |
| **MRR** | Monthly Recurring Revenue — receita recorrente mensal |
| **ROI** | Return on Investment — retorno sobre o investimento |
| **Payback** | Tempo para o investimento se pagar |
| **Equity** | Participação societária da empresa |
| **Valuation** | Valor estimado total da empresa |
| **Seed** | Rodada de investimento inicial de uma startup |
| **Make vs. Buy** | Decisão de construir internamente vs. comprar/assinar uma solução pronta |
| **C-level** | Executivos de alto nível: CEO, CTO, CFO, COO |
| **TCO** | Total Cost of Ownership — custo total de propriedade ao longo do tempo |
| **LGPD** | Lei Geral de Proteção de Dados — lei brasileira de privacidade |
