---
name: veiculo_proprietario_atual-mcp
description: Skill da REST API do Proprietário Atual do Veículo na MCP.AI: 1 endpoint em /api/veiculo_proprietario_atual. Identifica o proprietário atual de um veículo a partir da placa na base nacional de trânsito, com os dados do registro (RENAVAM, chassi, ano, cor e município). Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Proprietário Atual do Veículo — REST API skill

Você tem acesso à **Proprietário Atual do Veículo** REST API na MCP.AI.

> Identifica o proprietário atual de um veículo a partir da placa na base nacional de trânsito, com os dados do registro (RENAVAM, chassi, ano, cor e município). Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/veiculo_proprietario_atual
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/veiculo_proprietario_atual/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"Placa":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/veiculo_proprietario_atual/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `veiculo_proprietario_atual_consultar`

Identifica o proprietário atual de um veículo a partir da placa na base nacional de trânsito, com os dados do registro (RENAVAM, chassi, ano, cor e município). _(POST /api/veiculo_proprietario_atual/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `Placa` | string | Sim | Parâmetro de consulta "Placa". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_veiculo_proprietario_atual` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
