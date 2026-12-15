# Requisitos funcionais — MVP da Entrega 01

## Objetivo

Receber uma demanda manual e produzir uma recomendação de qualidade fundamentada em contexto de negócio, técnico e de testes, sempre sujeita à revisão humana.

## Requisitos

| ID | Requisito | Critério de aceite resumido |
|---|---|---|
| RF-01 | Permitir o acionamento manual da análise. | A pessoa usuária informa a demanda e as referências disponíveis. |
| RF-02 | Coletar o contexto de negócio e técnico indicado na demanda. | As fontes consultadas são identificadas no resultado. |
| RF-03 | Selecionar o contexto relevante para a análise. | O resultado informa quais fontes foram usadas e quais ficaram indisponíveis ou não foram selecionadas. |
| RF-04 | Identificar lacunas, ambiguidades e informações necessárias para refinamento. | Ausência de informação é reportada como lacuna; não como inexistência de funcionalidade. |
| RF-05 | Analisar conjuntamente requisito, implementação disponível e testes existentes. | Riscos e impactos distinguem evidências de hipóteses. |
| RF-06 | Recomendar uma estratégia de testes orientada a risco. | Cada recomendação informa prioridade, justificativa e camada de teste aplicável. |
| RF-07 | Gerar um relatório estruturado. | O relatório contém resumo, evidências, riscos, recomendações, limitações e pontos para revisão humana. |
| RF-08 | Preservar a decisão humana. | O agente não publica resultados nem executa código ou testes autonomamente. |

## Entradas mínimas

- Descrição da demanda.
- Referências disponíveis, como Issue, requisitos, arquivos, testes ou componentes.
- Identificação do repositório ou escopo técnico quando aplicável.

## Saída esperada

Uma análise rastreável que relacione demanda, evidências, lacunas, riscos, impactos potenciais, testes existentes e estratégia recomendada.

## Fora do escopo da Entrega 01

- Gatilhos automáticos, monitoramento de projetos e publicação automática.
- Análise de Pull Requests e Git Diff.
- Geração ou execução autônoma de código e testes.
- Interface gráfica, persistência obrigatória e suporte genérico a múltiplas plataformas.
