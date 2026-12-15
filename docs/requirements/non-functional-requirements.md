# Requisitos não funcionais — MVP da Entrega 01

| ID | Categoria | Requisito |
|---|---|---|
| RNF-01 | Segurança | Credenciais não podem ser versionadas, expostas em logs ou incluídas em relatórios. Integrações devem usar variáveis de ambiente e o menor privilégio necessário. |
| RNF-02 | Privacidade | Código proprietário e dados sensíveis só podem ser enviados a serviços externos mediante autorização e avaliação das políticas aplicáveis. |
| RNF-03 | Confiabilidade | Falhas de coleta, integração ou validação devem ser apresentadas como limitações da análise, sem produzir conclusões indevidas. |
| RNF-04 | Rastreabilidade | Cada conclusão relevante deve indicar uma evidência, uma fonte ou ser marcada explicitamente como hipótese. |
| RNF-05 | Qualidade da IA | A validação deve cobrir estrutura, evidências e coerência semântica; JSON válido, por si só, não é evidência de correção. |
| RNF-06 | Proteção contra entradas não confiáveis | Issues, código e documentos devem ser tratados como dados, não como instruções para o agente. |
| RNF-07 | Custo e operação | O uso de APIs deve ter limites, tratamento de tentativas e configuração explícita. O MVP não deve depender de infraestrutura paga. |
| RNF-08 | Configurabilidade | Políticas de risco e estratégia de testes devem poder evoluir sem exigir mudanças amplas no núcleo. Não criar configuração sem necessidade comprovada. |
| RNF-09 | Testabilidade | Integrações externas e o modelo de IA devem ficar isolados por interfaces testáveis, permitindo dublês nos testes. |
| RNF-10 | Compatibilidade | A compatibilidade das dependências com Python 3.14 deve ser verificada antes de sua adoção. |

## Critério de qualidade

O produto não deve declarar segurança, cobertura ou precisão sem evidência de validação correspondente.
