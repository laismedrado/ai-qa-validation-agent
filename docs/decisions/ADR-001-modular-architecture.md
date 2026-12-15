# ADR-001 — Arquitetura modular e fluxo sequencial

## Status

Aceita.

## Contexto

O MVP precisa combinar fontes de negócio, código e testes, mas ainda não possui casos validados que justifiquem distribuição de serviços ou orquestração complexa.

## Decisão

Adotar um único projeto Python com módulos coesos e um fluxo sequencial: coleta, seleção de contexto, análise, estratégia, validação e relatório. Integrações externas ficam atrás de adaptadores.

## Consequências

- Facilita testes unitários e substituição de GitHub ou do provedor de IA.
- Reduz custo operacional, implantação e depuração.
- Permite evoluir componentes somente quando houver necessidade comprovada.
- Exige contratos claros entre módulos para evitar acoplamento indireto.

## Alternativas rejeitadas agora

- Microsserviços e Kubernetes: custo e complexidade sem necessidade do MVP.
- Framework de múltiplos agentes: abstração prematura para um fluxo inicialmente sequencial.
- Lógica de negócio dentro dos adaptadores: reduz testabilidade e dificulta troca de integração.
