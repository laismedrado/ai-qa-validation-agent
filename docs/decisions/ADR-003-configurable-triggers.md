# ADR-003 — Acionamento manual no MVP e gatilhos configuráveis posteriormente

## Status

Aceita.

## Contexto

O produto deverá, no futuro, integrar-se ao fluxo das squads. Porém, monitoramento de eventos, deduplicação, permissões e publicação controlada acrescentam riscos que não validam o objetivo principal da primeira entrega: a qualidade da análise.

## Decisão

Na Entrega 01, a análise será iniciada manualmente. Gatilhos configuráveis, monitoramento de GitHub Projects, histórico e controle de processamento duplicado ficam para a Entrega 02.

## Consequências

- Permite validar utilidade, fundamentação e rastreabilidade com menor superfície de integração.
- Evita processamentos inesperados e consumo involuntário de APIs.
- Mantém a revisão humana antes de qualquer publicação.
- A futura interface de acionamento deve permanecer separada do workflow analítico para suportar novos gatilhos sem reescrever o núcleo.

## Alternativas rejeitadas agora

- Webhooks e processamento automático desde o início: requerem controles operacionais ainda não validados.
- Agendamento recorrente: não atende melhor ao MVP e pode gerar análises sem demanda relevante.
