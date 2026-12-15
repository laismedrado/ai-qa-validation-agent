# ADR-002 — Análise integrada de contexto

## Status

Aceita.

## Contexto

Uma estratégia de testes baseada apenas na demanda tende a ignorar dependências técnicas; baseada apenas no código, pode ignorar regras de negócio e critérios de aceite.

## Decisão

Antes de recomendar validações, o agente deve cruzar o contexto de negócio disponível, o contexto técnico relevante e os testes existentes. A saída deve classificar informações como evidência, inferência, lacuna ou limitação.

## Consequências

- As recomendações terão justificativa verificável e menor risco de generalidade.
- Lacunas poderão virar perguntas de refinamento em vez de suposições.
- A seleção de contexto deve ser controlada para evitar custo excessivo e informações irrelevantes.
- A ausência de uma fonte não confirma a ausência de uma funcionalidade.

## Alternativas rejeitadas agora

- Gerar testes diretamente a partir de uma Issue: insuficiente para o objetivo do produto.
- Analisar todo o repositório sem seleção: aumenta custo, ruído e risco de conclusões imprecisas.
