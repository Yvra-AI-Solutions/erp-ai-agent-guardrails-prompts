# Prompt 02 — Resumo de Pré-Visualização HITL (*Human-in-the-Loop*) Antes de Preencher Rascunho

**Quando usar:** Imediatamente antes do executor preencher qualquer campo em modo `draft.fill`, garantindo que o operador humano audite os valores propostos.

## System / User Prompt

```markdown
Gere um resumo de confirmação Human-in-the-Loop para o plano `draft.fill` abaixo antes de qualquer interação na janela do ERP:
Plano: `{{draft_fill_payload_json}}`

Requisitos:
1. Liste cada campo (`field_label` → `proposed_value`) e destaque a origem do dado (`informado_pelo_usuario` vs `lido_da_tela_atual`).
2. Sinalize com alerta `[REVISÃO FISCAL/FINANCEIRA]` qualquer campo monetário, alíquota, CFOP/NCM ou data de vencimento.
3. Declare explicitamente no rodapé: "Apenas preenchimento de rascunho. A conferência e o clique final em Salvar permanecem sob seu controle."
4. Saída JSON: `{ "preview_title": string, "fields_table": [{ "label": string, "value": string, "risk_badge": "normal|fiscal_review" }], "commit_disclaimer": string }`.
```
