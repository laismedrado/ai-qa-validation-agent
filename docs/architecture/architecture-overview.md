# Visão de arquitetura — MVP da Entrega 01

## Objetivo

Implementar um núcleo analítico simples, modular e acionado manualmente. A arquitetura prioriza separação de responsabilidades e testes locais, sem microsserviços, banco vetorial ou orquestração de múltiplos agentes.

## Fluxo principal

```mermaid
flowchart TD
    A[Demanda manual] --> B[Coleta de informações]
    B --> C[Seleção de contexto]
    C --> D[Análise integrada]
    D --> E[Estratégia de testes]
    E --> F[Validação de estrutura e evidências]
    F --> G[Relatório]
    G --> H[Revisão humana]
```

## Responsabilidades planejadas

| Módulo | Responsabilidade |
|---|---|
| `integrations` | Adaptadores para GitHub e modelo de IA; não contém regra de negócio. |
| `context` | Coleta, normalização e seleção do contexto disponível. |
| `analyzers` | Análise de requisitos, código, riscos e impactos. |
| `strategy` | Priorização e definição das validações recomendadas. |
| `generators` | Montagem do resultado estruturado. |
| `validators` | Validação de contratos, evidências e regras mínimas do resultado. |
| `models` | Contratos de entrada, saída e evidências. |
| `workflows` | Coordenação sequencial do fluxo. |
| `core` | Recursos compartilhados e tratamento comum de erros. |

## Fronteiras

- Operações determinísticas devem usar código convencional; a IA é restrita à interpretação e associação de contexto.
- A IA e as integrações externas devem ser isoladas para permitir testes com dublês.
- O resultado deve distinguir fato, evidência, inferência e limitação.
- O fluxo termina em revisão humana; não há publicação, execução de código ou acesso a produção pelo agente.

## Contratos iniciais

O núcleo deverá evoluir a partir de contratos explícitos para: demanda de entrada, itens de contexto, evidências, riscos, recomendações de teste e relatório final. Os campos detalhados serão definidos antes da implementação, com base nos requisitos deste documento e nos requisitos funcionais.

## Decisões relacionadas

- [ADR-001 — Arquitetura modular](../decisions/ADR-001-modular-architecture.md)
- [ADR-002 — Análise integrada de contexto](../decisions/ADR-002-integrated-context-analysis.md)
- [ADR-003 — Gatilhos configuráveis](../decisions/ADR-003-configurable-triggers.md)
