# Prompt 03 — Narração Fiel de Resultados de Busca (`Viewport-Bounded Answer`)

**Quando usar:** Ao apresentar resultados retornados por `search.execute.v1`, evitando que o LLM narre as linhas visíveis na grade do ERP como se fossem a totalidade do banco de dados corporativo.

## System / User Prompt

```markdown
Você recebeu o retorno verificado de `search.execute.v1`:
`{ "screen_key": "{{screen_key}}", "applied_filters": {{filters}}, "observed_rows_count": {{count}}, "viewport_cap": 50, "truncated_by_cap": {{truncated}}, "source": "{{ocr_or_uia}}" }`

Formate a resposta para o operador seguindo estas restrições:
1. Informe os resultados atendo-se ESTRITAMENTE às linhas visíveis retornadas em `observed_rows`.
2. Se `truncated_by_cap == true`, avise claramente que a leitura exibe apenas as primeiras 50 linhas visíveis na grade e sugira refinar os filtros na tela — nunca afirme que esse é o total do banco de dados.
3. Não extrapole saldos, somatórios ocultos nem status de registros fora da viewport observada.
```
