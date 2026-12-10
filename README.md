# Boas Práticas de Implementação de Agentes de IA sobre ERPs (Sem Expor o Banco de Dados)

![Guardrails Determinísticos de UI Protegendo o Banco do ERP](./assets/hero.png)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![OWASP LLM06:2025](https://img.shields.io/badge/Security-OWASP%20LLM06-cd4189.svg)](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)
[![Yvra AI Solutions](https://img.shields.io/badge/Yvra%20AI-yvra--ai.com-6e2049.svg)](https://www.yvra-ai.com)

> **Cookbook Developer-First** com prompts *fail-closed* e contrato JSON Schema para mitigar **OWASP LLM06:2025 (Excessive Agency)** em agentes corporativos sobre ERPs — isolando 100% o banco de dados por meio de operadores determinísticos de UI e revisão humana (HITL).

## Arquitetura Defense-in-Depth Abaixo da Camada do Modelo

Conceder credenciais SQL ou cliques cegos `(x, y)` a um LLM contorna regras fiscais, triggers de tela e alçadas nativas do ERP. A boa prática separa capacidades em escopos disjuntos (`search.execute`, `draft.fill`, `guidance.show`) e mantém o humano como único autor de commits persistentes.

![Arquitetura Comparativa: Banco Exposto vs. Operador Determinístico de UI](./assets/diagram.svg)

## Prompts & Contratos Incluídos

| Arquivo | Objetivo | Saída Estruturada |
| :--- | :--- | :--- |
| [`prompts/01-roteador-escopos-disjuntos.md`](./prompts/01-roteador-escopos-disjuntos.md) | Separar busca/leitura (`search.execute`), rascunho (`draft.fill`) e fallback visual (`guidance.show`) | [`schemas/operator-action.schema.json`](./schemas/operator-action.schema.json) |
| [`prompts/02-preview-hitl-rascunho.md`](./prompts/02-preview-hitl-rascunho.md) | Gerar cartão de auditoria HITL obrigatório antes de preencher qualquer campo | JSON `preview_title` + `fields_table[]` |
| [`prompts/03-narracao-viewport-bounded.md`](./prompts/03-narracao-viewport-bounded.md) | Impedir o agente de extrapolar linhas da grade visível como se fossem o total do banco | Resposta fiel à viewport observada |

## Ecossistema Complementar (Yvra AI Solutions)

- **Guia Executivo B2B:** [Boas práticas de implementação de agentes de IA sobre ERPs — Blog Yvra AI](https://www.yvra-ai.com/blog/boas-praticas-implementacao-agentes-ia-erp)
- **Série Completa no GitHub (`Yvra-AI-Solutions`):**
  - [`erp-ui-reverse-engineering-prompts`](https://github.com/Yvra-AI-Solutions/erp-ui-reverse-engineering-prompts) — Engenharia reversa não invasiva de fluxos de ERP
  - [`gemini-ai-finops-routing-prompts`](https://github.com/Yvra-AI-Solutions/gemini-ai-finops-routing-prompts) — Roteamento Multi-Tier & Batch API com Gemini IA
  - [`lgpd-erp-ai-privacy-prompts`](https://github.com/Yvra-AI-Solutions/lgpd-erp-ai-privacy-prompts) — LGPD, redação determinística na borda e *crypto-shredding*
  - [`delphi-vcl-a2ui-webmcp-prompts`](https://github.com/Yvra-AI-Solutions/delphi-vcl-a2ui-webmcp-prompts) — Desktop VCL/Delphi + A2UI v1.0 + W3C WebMCP

## Fontes e Referências

1. **OWASP GenAI Security Project — LLM06:2025 Excessive Agency:** https://genai.owasp.org/llmrisk/llm062025-excessive-agency/
2. **NIST CSF 2.0 (`PR.AA-05` Least Privilege):** https://csf.tools/reference/nist-cybersecurity-framework/v2-0/pr/pr-aa/pr-aa-05/
3. **JSON Schema Draft 2020-12:** https://json-schema.org/draft/2020-12/schema
4. **NIST AI Risk Management Framework (AI RMF 1.0):** https://www.nist.gov/itl/ai-risk-management-framework
