# Assistente Financeiro Contextual com MCP (Pluggy + Plaid)

Assistente conversacional em português que leva a consulta bancária para o momento de decisão do cliente, integrando documentação de Open Finance (**Pluggy**) e dados bancários simulados (**Plaid**) por meio do **Model Context Protocol (MCP)**.

> **Aviso:** Esta aplicação utiliza dados bancários estritamente fictícios provenientes do ambiente Sandbox da Plaid para fins de estudo e portfólio.

🔗 **App publicado no Lovable:** [COLE_AQUI_O_LINK_DO_SEU_APP_PUBLICADO]

---

## 1. Onde o cliente já está e o que o assistente responde

* **Cenário de uso:** Plataforma de planejamento de viagens (**Codelab Travel Pay**). Em vez de interromper a jornada de reserva para abrir o aplicativo do banco, o cliente conversa com o assistente financeiro na própria tela para validar seu poder de compra.
* **Perguntas respondidas:**
  * Consulta de saldo disponível em conta corrente e poupança.
  * Consulta de fatura atual e limite livre no cartão de crédito.
  * Agrupamento de gastos recentes por categoria e identificação de padrões de consumo.
  * Explicações conceituais sobre Open Finance e funcionamento de conexões bancárias (`Items`).
* **Origem de cada dado:**
  * **Conceitos de Open Finance Brasil:** Servidor MCP oficial da **Pluggy** (`Streamable HTTP`).
  * **Contas, saldos e transações simuladas:** Servidor MCP da **Plaid** (`STDIO` / Sandbox), estruturados na base de conhecimento do chat.

---

## 2. Como configurar os servidores MCP

O template completo de configuração está disponível em [`docs/mcp.example.json`](./docs/mcp.example.json).

### Pluggy (Documentação — Streamable HTTP)
Não exige chave de API; conecta diretamente à documentação técnica:
```json
{
  "mcpServers": {
    "pluggy-docs": {
      "url": "https://mcp.pluggy.ai/mcp"
    }
  }
}
```

### Plaid (Dados Sandbox — STDIO)
Requer `client_id` e `secret` obtidos no painel Sandbox da Plaid e o executor `uvx` (`uv`) instalado no sistema:
```json
{
  "mcpServers": {
    "plaid": {
      "command": "uvx",
      "args": ["mcp-server-plaid"],
      "env": {
        "PLAID_CLIENT_ID": "seu_client_id_sandbox",
        "PLAID_SECRET": "seu_secret_sandbox",
        "PLAID_ENV": "sandbox"
      }
    }
  }
}
```

---

## 3. Especificação no Lovable e Evoluções

A especificação completa enviada ao Lovable está documentada em [`docs/prompt-lovable.md`](./docs/prompt-lovable.md).

* **Ajustes realizados pós-geração:**
  * Separação visual entre **saldo disponível** (conta corrente/poupança) e **dívida/fatura atual** (cartão de crédito), evitando confusão na leitura dos dados retornados pela Plaid.
  * Tratamento explícito da convenção de sinais da Plaid (valores positivos = saídas; valores negativos = entradas).
  * Inclusão de banner fixo sinalizando ambiente fictício de demonstração.
* **Melhoria escolhida:**
  * **Conversão automática USD → BRL com cotação declarada** nas respostas e nos cards de resumo, permitindo que o cliente visualize tanto o valor original da base Sandbox quanto o equivalente em reais.

---

## 4. Evidências de Funcionamento

### Consulta via MCP e Tabelas de Padrões de Gasto
![Tabelas de padrões de gasto geradas via MCP](./assets/evidencia-mcp-tabelas.png)

### Conversa no Web App Publicado
![Chat financeiro publicado no Lovable](./assets/evidencia-chat-lovable.png)
