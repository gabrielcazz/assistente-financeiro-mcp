# Especificação do Assistente Financeiro (Prompt Lovable)

## Contexto e Cenário
Criar um web app em formato de chat em português chamado **Codelab Travel Pay** (assistente financeiro integrado a uma plataforma de planejamento de viagens). O objetivo é permitir que o cliente consulte seu saldo, limite do cartão e histórico de gastos antes de fechar reservas, sem precisar sair da plataforma.

## Regras de Negócio (Padrão Plaid Sandbox)
1. **Aviso Obrigatório:** Exibir no topo da tela um banner discreto informando: *"Ambiente de demonstração: os dados financeiros exibidos são fictícios (Sandbox)."*
2. **Sinal das Transações:**
   - Valores **positivos (`> 0`)** representam **saídas / gastos** (débitos).
   - Valores **negativos (`< 0`)** representam **entradas / reembolsos** (créditos).
3. **Cartão de Crédito vs. Conta Corrente:**
   - O saldo de contas do tipo `checking` / `savings` é dinheiro disponível.
   - O saldo (`current`) de contas do tipo `credit` deve ser explicado claramente como **fatura atual / dívida acumulada**, e não como saldo disponível.
4. **Conversão de Moeda (Melhoria):**
   - Exibir os valores originais em USD (padrão da base fictícia) acompanhados da conversão estimada em Reais (BRL), informando a cotação utilizada (ex.: `1 USD = 5,80 BRL`).

## Dados Fictícios Locais (Extraídos via MCP Plaid)
- **Conta Corrente (`Checking`):** Saldo disponível de $ 2.450,00
- **Conta Poupança (`Savings`):** Saldo disponível de $ 5.120,00
- **Cartão de Crédito (`Credit Card`):** Fatura atual de $ 410,50 (Limite total: $ 2.000,00)
- **Transações Recentes:**
  - `+$ 85,40` — Uber Eats (Alimentação)
  - `+$ 320,00` — Companhia Aérea / Passagens (Viagem)
  - `+$ 45,00` — Spotify / Assinaturas (Serviços)
  - `-$ 1.500,00` — Transferência Recebida (Entrada)

## Interface e Experiência
- Layout limpo com painel lateral de resumo rápido das contas e área principal de chat.
- Botões de sugestão rápida acima do campo de texto (ex.: *"Qual meu saldo livre para viajar?"*, *"Resumo de gastos por categoria"*, *"Por que meu cartão aparece como dívida?"*).
- Suporte a tabelas Markdown nas respostas do assistente.
