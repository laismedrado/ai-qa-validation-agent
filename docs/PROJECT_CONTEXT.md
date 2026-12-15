# AI QA Validation Agent

## 1. Identificação

| Informação | Descrição |
|---|---|
| Projeto | AI QA Validation Agent |
| Responsável | Laís Medrado |
| Repositório | laismedrado/ai-qa-validation-agent |
| Aplicação de referência | Practice Software Testing — Toolshop |
| Versão documental | 0.1 |
| Fase | Desenvolvimento inicial |
| Idioma da documentação | Português do Brasil |
| Estratégia | Desenvolvimento incremental |
| Licença do repositório | MIT |

## 2. Visão do produto

Desenvolver um agente de inteligência artificial especializado em engenharia de qualidade de software, capaz de apoiar decisões estratégicas de testes durante o ciclo de desenvolvimento.

O agente deverá realizar análises contextualizadas, cruzando informações de negócio e informações técnicas da aplicação.

O produto não deverá se limitar à geração de cenários de testes ou scripts automatizados.

Seu principal objetivo será identificar riscos, lacunas, impactos e necessidades de validação, produzindo recomendações fundamentadas em evidências.

## 3. Problemas que o produto pretende resolver

- Requisitos incompletos ou ambíguos.
- Critérios de aceite insuficientes.
- Regras de negócio não documentadas.
- Identificação tardia de riscos.
- Falta de conhecimento sobre dependências técnicas.
- Dificuldade de identificar impactos indiretos.
- Estratégias de testes genéricas.
- Testes redundantes.
- Regressões desnecessariamente extensas.
- Falta de rastreabilidade.
- Desalinhamento entre requisitos e implementação.
- Recomendações de IA sem fundamentação técnica.

## 4. Proposta de valor

Transformar informações distribuídas entre requisitos, código-fonte, documentação e testes existentes em uma estratégia de qualidade contextualizada.

O agente deverá apoiar profissionais de qualidade e equipes de desenvolvimento, sem substituir a responsabilidade humana sobre decisões críticas.

## 5. Público-alvo

- Analistas de qualidade.
- Engenheiros de qualidade.
- Engenheiros de automação.
- Desenvolvedores.
- Tech Leads.
- Product Owners.
- Squads de desenvolvimento.
- Empresas de software.

## 6. Fontes de contexto

### 6.1. Contexto de negócio

- Issues.
- User Stories.
- Critérios de aceite.
- Regras de negócio.
- Documentação funcional.
- Fluxos de utilização.
- Perfis de usuários.
- Permissões.
- Restrições conhecidas.

### 6.2. Contexto técnico

- Código-fonte.
- Classes e funções.
- Componentes.
- Serviços.
- APIs.
- Dependências.
- Arquitetura.
- Schemas.
- Models.
- Migrations.
- Relacionamentos.
- Constraints.
- Testes existentes.
- Configurações relevantes.
- Git Diff, em uma entrega posterior.

### 6.3. Contexto operacional

Em entregas posteriores:

- Etapas do fluxo da squad.
- Movimentações de cards.
- Pull Requests.
- Histórico de análises.
- Políticas de risco.
- Configurações de estratégia de testes.

## 7. Comportamento esperado

O agente deverá:

1. Receber uma demanda.
2. Identificar as informações de negócio disponíveis.
3. Selecionar o contexto técnico relevante.
4. Identificar informações ausentes.
5. Investigar relações entre requisitos e implementação.
6. Identificar possíveis inconsistências.
7. Avaliar riscos e impactos.
8. Investigar testes existentes.
9. Recomendar as validações necessárias.
10. Justificar as recomendações.
11. Indicar evidências e limitações.
12. Disponibilizar o resultado para revisão humana.

O agente não deverá assumir que informações ausentes representam funcionalidades inexistentes.

Também não deverá declarar impactos como confirmados quando existirem apenas indícios.

## 8. Estratégia de análise integrada

A análise deverá considerar conjuntamente:

### Perspectiva de negócio

O que precisa funcionar, para quem, em quais condições e respeitando quais regras.

### Perspectiva técnica

Como a aplicação está implementada, quais componentes estão envolvidos e quais dependências podem ser afetadas.

### Perspectiva de qualidade

Quais riscos precisam ser mitigados, quais validações já existem e quais testes adicionais são necessários.

A estratégia de testes deverá resultar do cruzamento dessas perspectivas.

## 9. Estratégia de testes recomendada pelo agente

O agente deverá avaliar a necessidade de diferentes camadas de testes:

- Unitários.
- Componentes.
- API.
- Contrato.
- Integração.
- Banco de dados.
- Ponta a ponta.
- Usabilidade.
- Segurança.
- Regressão.

Nem todas as camadas deverão ser recomendadas para todas as demandas.

Cada recomendação deverá possuir justificativa técnica e relação com os riscos identificados.

O agente deverá explicar também exclusões relevantes, evitando redundância e esforço desnecessário.

## 10. Resultados esperados

A análise poderá apresentar:

- Resumo da demanda.
- Lacunas de requisitos.
- Perguntas para refinamento.
- Inconsistências.
- Problemas de testabilidade.
- Riscos identificados.
- Impactos diretos e indiretos potenciais.
- Componentes relacionados.
- Testes existentes identificados.
- Lacunas de cobertura.
- Estratégia de testes.
- Cenários recomendados.
- Priorização.
- Justificativas.
- Evidências.
- Limitações.
- Pontos que exigem revisão humana.

As evidências deverão referenciar fontes reais, sempre que disponíveis.

## 11. Arquitetura inicial

Adotar uma arquitetura modular, com fluxo sequencial e responsabilidades bem definidas.

Fluxo conceitual:

    Entrada da demanda
           ↓
    Coleta de informações
           ↓
    Seleção de contexto relevante
           ↓
    Análise integrada
           ↓
    Geração da estratégia de testes
           ↓
    Validação estrutural e de evidências
           ↓
    Relatório
           ↓
    Revisão humana

A inteligência artificial será utilizada para atividades que exigem interpretação, associação de contexto e raciocínio.

Operações determinísticas deverão utilizar código convencional sempre que possível.

## 12. Responsabilidades arquiteturais

| Componente | Responsabilidade |
|---|---|
| Integrations | Comunicação com serviços externos. |
| Context | Coleta, organização e seleção de informações. |
| Analyzers | Análise de requisitos, código, riscos e impactos. |
| Strategy | Definição da estratégia de testes. |
| Generators | Geração de resultados estruturados. |
| Validators | Validação de respostas e evidências. |
| Models | Contratos e estruturas de dados. |
| Prompts | Instruções utilizadas pelo modelo de IA. |
| Workflows | Coordenação das etapas de processamento. |
| Triggers | Acionamento configurável em entregas posteriores. |
| Storage | Persistência quando necessária. |
| Core | Recursos compartilhados. |

A existência de um diretório não implica necessidade de implementação imediata.

A arquitetura poderá evoluir conforme necessidades comprovadas.

## 13. Stack tecnológica

| Tecnologia | Finalidade | Situação |
|---|---|---|
| Python | Linguagem principal | Definida |
| Gemini API | Modelo de inteligência artificial | Planejada |
| GitHub API | Integração com repositórios e Issues | Planejada |
| Pydantic | Validação de contratos de dados | Planejada |
| YAML | Configurações | Planejada |
| Pytest | Testes automatizados | Planejada |
| Markdown | Documentação | Definida |
| Mermaid | Diagramas arquiteturais | Proposta |
| GitHub Actions | Automação de validações | Planejada |
| SQLite | Persistência local | Avaliação posterior |
| Playwright | Execução futura de testes web | Evolução |
| Postman/Newman | Execução futura de testes de API | Evolução |
| Streamlit | Possível interface futura | Evolução |

A compatibilidade das dependências com a versão do Python deverá ser verificada antes da instalação.

## 14. Restrições arquiteturais

Não introduzir inicialmente:

- Microsserviços.
- Kubernetes.
- Docker como dependência obrigatória.
- Banco de dados vetorial.
- RAG complexo.
- Frameworks de múltiplos agentes.
- Infraestrutura paga.
- Conexões com bancos de produção.
- Execução autônoma de código produzido pela IA.

Essas tecnologias poderão ser reavaliadas caso exista necessidade comprovada.

## 15. Roadmap aprovado

### Entrega 01 — Núcleo inteligente

Objetivo: validar a capacidade analítica do agente.

Escopo:

- Acionamento manual.
- Integração com GitHub.
- Integração com Gemini.
- Leitura de Issues.
- Coleta de informações.
- Seleção de contexto relevante.
- Análise de requisitos.
- Análise de código-fonte.
- Análise de schemas e migrations.
- Identificação de testes existentes.
- Identificação de lacunas e riscos.
- Análise integrada.
- Geração de estratégia de testes.
- Validação estrutural e de evidências.
- Avaliação das respostas.
- Revisão humana.

Critério de sucesso: produzir uma análise útil, fundamentada e verificável para demandas da aplicação de referência.

### Entrega 02 — Agente proativo

Objetivo: integrar o agente ao fluxo de trabalho das squads.

Escopo:

- Gatilhos configuráveis.
- Monitoramento do GitHub Projects.
- Identificação de movimentações relevantes.
- Publicação controlada de resultados.
- Histórico de análises.
- Controle de processamento duplicado.
- Persistência adequada ao ambiente.

O agente deverá respeitar diferentes processos de desenvolvimento, sem exigir um fluxo único.

### Entrega 03 — Análise de mudanças

Objetivo: revisar a estratégia de qualidade com base na implementação realizada.

Escopo:

- Análise de Pull Requests.
- Análise de Git Diff.
- Identificação de alterações.
- Investigação de dependências.
- Análise de impactos diretos e indiretos.
- Revisão dos riscos.
- Regressão seletiva.
- Atualização da estratégia de testes.

### Evoluções futuras

- Geração de scripts automatizados.
- Integração com Playwright.
- Integração com Postman/Newman.
- Execução controlada de testes.
- Interface gráfica.
- Suporte a outras plataformas.
- Suporte a diferentes aplicações.
- Métricas avançadas.

## 16. Segurança e privacidade

Controles planejados:

- Proteção de credenciais.
- Permissões mínimas.
- Sanitização de informações.
- Validação de entradas e saídas.
- Tratamento de Prompt Injection.
- Controle de consumo de APIs.
- Tratamento de erros.
- Limitação de tentativas.
- Revisão humana.
- Proteção de informações em logs.
- Restrições sobre publicação e execução automática.

A utilização de código proprietário em serviços externos dependerá de autorização e avaliação das políticas de tratamento de dados.

Os controles deverão ser implementados e testados antes de qualquer declaração de segurança.

## 17. Avaliação da inteligência artificial

A qualidade do agente deverá ser avaliada utilizando demandas de referência e análises humanas.

Critérios iniciais:

| Critério | Avaliação |
|---|---|
| Fundamentação | As evidências apresentadas são reais e relevantes? |
| Cobertura | Os principais riscos conhecidos foram identificados? |
| Precisão | As conclusões são coerentes com o contexto? |
| Relevância | Os testes recomendados são necessários? |
| Rastreabilidade | Existe relação entre requisitos, riscos e testes? |
| Segurança | As informações estão adequadamente protegidas? |

Os critérios e métricas poderão evoluir após os primeiros experimentos.

Não utilizar apenas a percepção de qualidade textual como evidência de eficácia.

## 18. Aplicação de referência

Utilizar inicialmente o fork Practice Software Testing — Toolshop.

Repositório:

laismedrado/practice-software-testing

A aplicação será utilizada como ambiente de referência para investigar requisitos, código, APIs, estruturas de dados e testes.

A arquitetura e as versões efetivamente utilizadas pela aplicação deverão ser verificadas durante a implementação.

O suporte a qualquer aplicação não será considerado uma capacidade comprovada do MVP.

## 19. Ambiente de desenvolvimento

Priorizar desenvolvimento na nuvem, reduzindo a dependência de recursos computacionais locais.

Ferramentas previstas:

- ChatGPT.
- Codex.
- GitHub.
- GitHub Actions.
- GitHub Codespaces, quando necessário.

O GitHub deverá ser a fonte oficial do código e da documentação.

Priorizar recursos gratuitos ou já disponíveis, evitando custos adicionais sem aprovação.

## 20. Estado conhecido do projeto

| Atividade | Status |
|---|---|
| Criação do repositório | Concluída |
| Fork do Toolshop | Concluída |
| Configuração inicial do Git | Concluída |
| Ambiente Python local | Configurado |
| Ambiente virtual local | Configurado |
| Estrutura inicial de diretórios | Concluída |
| Configuração inicial do gitignore | Concluída |
| Estratégia GitHub Flow | Definida |
| Branch de documentação | Criada e publicada |
| Revisão do escopo | Concluída |
| Roadmap incremental | Aprovado |
| Consolidação do contexto | Em revisão |
| Configuração do Codex | Pendente |
| Dependências do projeto | Pendente |
| Integração com Gemini | Pendente |
| Integração com GitHub | Pendente |
| Implementação do núcleo inteligente | Pendente |

### Branch de trabalho conhecida

docs/software-architecture

### Commits conhecidos

- 0c4cf4a — commit inicial.
- 15ecbfd — chore: initialize project structure.

A situação atual deverá ser confirmada diretamente no repositório antes de qualquer implementação.

## 21. Documentação prevista

- AGENTS.md
- docs/PROJECT_CONTEXT.md
- docs/architecture/architecture-overview.md
- docs/requirements/functional-requirements.md
- docs/requirements/non-functional-requirements.md
- docs/decisions/ADR-001-modular-architecture.md
- docs/decisions/ADR-002-integrated-context-analysis.md
- docs/decisions/ADR-003-configurable-triggers.md

Os documentos deverão ser objetivos, complementares e atualizados conforme a evolução do produto.

Evitar duplicação desnecessária de conteúdo.

## 22. Pendências técnicas

- Verificar o estado atual do repositório.
- Verificar a configuração do Codex.
- Validar a compatibilidade do Python 3.14 com as dependências.
- Verificar limites e políticas da Gemini API.
- Definir permissões necessárias do GitHub.
- Definir a estratégia inicial de seleção de contexto.
- Definir contratos de entrada e saída.
- Definir demandas de referência para avaliação.
- Avaliar persistência conforme o ambiente de execução.
- Implementar e validar controles de segurança.

## 23. Próxima atividade

Concluir a documentação arquitetural essencial e iniciar a primeira entrega funcional.

Antes de implementar:

1. Verificar o estado real do repositório.
2. Revisar as instruções do AGENTS.md.
3. Identificar arquivos existentes e alterações pendentes.
4. Apresentar a proposta técnica.
5. Solicitar autorização.

## 24. Gestão de mudanças

Este documento representa a versão inicial do contexto do produto.

A cada incremento, revisar as informações afetadas.

Decisões futuras deverão ser fundamentadas em necessidades, riscos e evidências.

Funcionalidades planejadas não deverão ser apresentadas como implementadas.

O roadmap poderá ser ajustado mediante avaliação técnica e aprovação da responsável pelo projeto.
