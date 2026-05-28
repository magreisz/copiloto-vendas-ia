# 🤖 Copiloto de Vendas com IA para Atendimento em Loja

> **Bootcamp:** Heineken — Inteligência Artificial Aplicada a Vendas | DIO  
> **Autor:** Mateus Gabriel dos Reis  
> **Tags:** AI Agents · ChatGPT · Engenharia de Prompt

---

## 📌 Descrição do Projeto

Este projeto apresenta um **Copiloto de Vendas com Inteligência Artificial**, projetado para apoiar profissionais comerciais em interações reais com clientes no ponto de venda.

A solução utiliza IA para:
- Estruturar **pitches de vendas** personalizados por perfil de cliente
- Responder **objeções** de forma consultiva e assertiva
- Organizar **informações sobre produtos** de forma acessível
- Orientar **follow-ups** estratégicos após cada visita

Um projeto prático que conecta tecnologia e estratégia comercial para gerar impacto direto nos resultados de vendas.

---

## 🎯 Objetivos

| # | Objetivo |
|---|---|
| 1 | Demonstrar como a IA pode atuar como copiloto em vendas presenciais |
| 2 | Criar prompts reutilizáveis para as principais situações de atendimento |
| 3 | Estruturar um fluxo completo de atendimento assistido por IA |
| 4 | Capacitar equipes comerciais a usarem IA sem conhecimento técnico |

---

## 🧠 Arquitetura da Solução

```
Cliente entra no PDV
        ↓
[Copiloto IA] ← Vendedor consulta pelo celular/tablet
        ↓
┌─────────────────────────────────────┐
│  1. Identificação do perfil         │
│  2. Sugestão de pitch               │
│  3. Resposta a objeções             │
│  4. Informações do produto          │
│  5. Orientação de fechamento        │
│  6. Registro de follow-up           │
└─────────────────────────────────────┘
        ↓
   Venda realizada ✅
```

---

## 💬 Prompts do Copiloto

Abaixo estão os prompts prontos para uso em qualquer IA (ChatGPT, Claude, Gemini, Copilot).

---

### 🔹 Prompt 1 — Identificação de Perfil do Cliente

```
Você é um copiloto de vendas especializado no setor de bebidas.
Com base nas informações abaixo, identifique o perfil do cliente e sugira a melhor abordagem:

Tipo de estabelecimento: [bar / restaurante / mercado / outro]
Porte: [pequeno / médio / grande]
Situação: [novo cliente / cliente ativo / cliente inativo]
Histórico: [sem histórico / compra esporádica / compra regular]

Responda com: perfil resumido, tom de abordagem recomendado e 3 pontos de abertura de conversa.
```

---

### 🔹 Prompt 2 — Geração de Pitch de Vendas

```
Você é um consultor comercial de bebidas. Crie um pitch de vendas curto (máximo 5 linhas) para apresentar o produto abaixo:

Produto: [nome do produto]
Diferencial principal: [ex: menor preço, maior giro, exclusividade, promoção ativa]
Perfil do cliente: [ex: dono de bar que prioriza preço]

O pitch deve ser direto, natural e evitar linguagem técnica ou corporativa.
```

---

### 🔹 Prompt 3 — Resposta a Objeções

```
Você é um vendedor experiente de bebidas. Responda à seguinte objeção de forma consultiva, sem pressionar o cliente:

Objeção: "[cole aqui a objeção do cliente]"
Contexto: [ex: cliente já tem fornecedor / acha o preço alto / não tem espaço]

Forneça: 1 resposta empática, 1 argumento de valor e 1 dica de fechamento.
```

---

### 🔹 Prompt 4 — Informações Rápidas sobre Produto

```
Você é um especialista em produtos de bebidas. Responda de forma simples e direta:

Produto: [nome do produto]
Dúvida do cliente: [ex: prazo de validade, forma de armazenamento, margem de lucro estimada, comparação com concorrente]

Seja objetivo. Use no máximo 3 linhas por resposta.
```

---

### 🔹 Prompt 5 — Planejamento de Follow-up

```
Após uma visita comercial, gere um plano de follow-up para o cliente abaixo:

Cliente: [tipo de PDV]
Resultado da visita: [ex: demonstrou interesse mas não fechou / pediu prazo / fechou pedido pequeno]
Próximo contato previsto: [ex: em 3 dias / semana que vem]

Sugira: canal de contato ideal, mensagem de abertura e argumento para retomada.
```

---

## 🔁 Fluxo Completo de Atendimento com o Copiloto

### Exemplo prático — Visita a um bar que nunca comprou

**Situação:** Vendedor chega a um bar novo. Dono parece ocupado e desconfiado.

---

**Passo 1 — Vendedor consulta o Prompt 1:**
> *"Bar pequeno, novo cliente, sem histórico"*

**Resposta do Copiloto:**
> Perfil: cliente cauteloso, prioriza confiança antes de preço.  
> Tom: descontraído e respeitoso.  
> Aberturas sugeridas: comentar sobre o movimento do bar, perguntar sobre os produtos mais pedidos, elogiar o espaço.

---

**Passo 2 — Vendedor usa o Prompt 2:**
> *Produto: Heineken Long Neck | Diferencial: alta rotatividade em bares de bairro*

**Pitch gerado:**
> "Hoje os bares de bairro que mais faturam são justamente os que têm Heineken na geladeira — ela é a primeira que o cliente pede pelo nome. A rotatividade é rápida, o que significa que o investimento retorna em dias, não semanas."

---

**Passo 3 — Cliente objeta:** *"Já tenho cerveja e não quero mudar."*

**Vendedor usa o Prompt 3 →** Copiloto responde:
> Empático: "Faz todo sentido ter um fornecedor de confiança."  
> Argumento: "A ideia não é substituir — é complementar. Ter Heineken ao lado da sua marca atual aumenta o ticket médio por mesa."  
> Fechamento: "Posso deixar um lote pequeno para você testar o giro esta semana?"

---

**Passo 4 — Após a visita, Prompt 5:**
> *Cliente interessado, pediu 3 dias para pensar*

**Plano de follow-up gerado:**
> Canal: WhatsApp (mais informal e rápido)  
> Mensagem: "Oi [nome], tudo bem? Passei para ver se surgiu alguma dúvida sobre a proposta. Tenho uma condição especial válida até sexta — posso reservar para você?"

---

## 📊 Resultados Esperados com o Copiloto

| Métrica | Sem Copiloto | Com Copiloto |
|---|---|---|
| Tempo médio de preparo por visita | 15–20 min | 2–3 min |
| Taxa de resposta a objeções | Depende da experiência | Padronizada e assertiva |
| Follow-ups realizados | Irregular | Estruturado e registrado |
| Onboarding de novos vendedores | 2–4 semanas | 3–5 dias |

---

## 🛠️ Ferramentas Utilizadas

| Ferramenta | Finalidade |
|---|---|
| **ChatGPT** | Geração e teste dos prompts |
| **Claude** | Refinamento de argumentos e revisão |
| **Google NotebookLM** | Estudo e curadoria das fontes |
| **GitHub** | Documentação e portfólio |

---

## 📚 Referências

- [HubSpot — AI in Sales](https://blog.hubspot.com/sales/ai-in-sales)
- [Salesforce — Artificial Intelligence in Sales](https://www.salesforce.com/blog/ai-in-sales/)
- [Prompt Engineering Guide](https://www.promptingguide.ai/pt)
- [Rock Content — ChatGPT para Vendas](https://rockcontent.com/br/blog/chatgpt-para-vendas/)

---

## ✅ Conclusão

O Copiloto de Vendas com IA é uma solução acessível, prática e imediatamente aplicável por qualquer equipe comercial — sem necessidade de conhecimento técnico em programação ou IA.

> 💬 *"A IA não substitui o vendedor. Ela transforma qualquer vendedor em um profissional de alto nível."*

---

*Projeto desenvolvido como parte do bootcamp **Heineken IA Aplicada a Vendas** na plataforma [DIO](https://dio.me).*
