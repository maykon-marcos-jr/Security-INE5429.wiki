# Implementação e Análise Crítica de Pipeline DevSecOps
---
O objetivo deste trabalho é desenvolver a capacidade prática de automação e auditoria de segurança em processos de integração e entrega contínua (CI/CD). 

Você deverá projetar, implementar e analisar criticamente um pipeline completo de DevSecOps aplicado a um sistema computacional de autoria própria.
- A escolha do sistema é parte fundamental da avaliação.

O pipeline deverá ser capaz de varrer o código, a infraestrutura e a aplicação em tempo de execução, gerando um relatório analítico sobre as vulnerabilidades encontradas.
## 1. A Escolha do Sistema
---
Você deve aplicar o pipeline em um projeto real e com nível adequado de complexidade.
- **O que é permitido:**
    - Projetos pessoais desenvolvidos fora da universidade, trabalhos robustos desenvolvidos em outras disciplinas,
        - ou um sistema construído com vibecoding.
    - O sistema precisa ter no mínimo interface web/API, integração com banco de dados e arquivos de configuração de infraestrutura
        - (ex: Dockerfile, Terraform).
- **O que não é aceito:**
    - Sistemas genéricos de tutoriais (ex: To-Do lists básicas), aplicações fictícias sem lógica de negócio real, ou projetos comerciais de empresas que já possuam esteiras de CI/CD estruturadas.
    - A escolha de um sistema de baixa complexidade (que não gere superfície de ataque suficiente para as ferramentas avaliarem) limitará a nota máxima do trabalho em 60%.
## 2. Requisitos do Pipeline
---
O aluno deverá configurar uma esteira automatizada (utilizando GitHub Actions, GitLab CI ou similar) que contemple, obrigatoriamente, as seguintes etapas de verificação:
- **Secret Detection:**
    - Varredura por credenciais, chaves de API e tokens vazados no histórico de commits.
- **SCA (Software Composition Analysis):**
    - Análise de vulnerabilidades em bibliotecas e dependências de terceiros.
- **SAST (Static Application Security Testing):**
    - Análise estática do código-fonte escrito pelo aluno em busca de padrões inseguros
    - (ex: Hardcoded credentials, falhas de sanitização).
- **IaC Scanning:**
    - Análise de configurações de Infraestrutura como Código para garantir conformidade de privilégios e configurações seguras.
    -  (Containers, Kubernetes, Terraform)
- **DAST (Dynamic Application Security Testing):**
    - Análise dinâmica contra a aplicação em execução (conteinerizada ou em staging) para identificar falhas exploráveis,
    - como Injections, XSS e quebras de autenticação.
## 3. Estrutura do Relatório Técnico
---
O trabalho será avaliado por meio da entrega de um relatório técnico aprofundado, que deve obrigatoriamente conter as seguintes seções:
- **Descrição do Sistema e Ferramental:**
    - Apresente a arquitetura do sistema escolhido, o contexto de uso, o stack tecnológico utilizado (linguagens, frameworks, banco de dados) e principalmente a plataforma de CI/CD com as ferramentas utilizadas para cada tipo de análise solicitada.
    - Se o repositório for público, inclua o link.
- **Evidências de Execução:**
    - Anexe os logs, resumos ou capturas de tela que comprovem a execução bem-sucedida de todas as ferramentas do pipeline no repositório.
- **Análise de Falsos Positivos e Alertas Irrelevantes:**
    - Identifique e discuta os alertas gerados pelas ferramentas que não representam riscos reais para o contexto do seu projeto (falsos positivos).
    - Explique tecnicamente por que esses alertas podem ser ignorados.
- **Identificação e Correção de Falhas Reais:**
    - Destaque as vulnerabilidades reais de médio ou maior risco encontradas.
    - O relatório deve conter a explicação da falha apontada pela ferramenta, o impacto potencial no seu sistema, e como a falha foi corrigida
    - (Pode ser inclusa a refatoração do código, ajuste de permissão de container, atualização de dependência, etc.).

Cada um dos itens acima corresponde a 25% da nota final.

A análise deve ir além da simples colagem de saídas de terminal, focando na interpretação técnica dos resultados. É esperado principalmente:
- **Completude técnica do Pipeline:**
    - Todas as cinco ferramentas exigidas (Secret, SCA, SAST, IaC, DAST) foram corretamente configuradas, integradas ao CI/CD e executadas com sucesso no sistema.
- **Análise Crítica dos Resultados:**
    - Capacidade de distinguir riscos reais de ruídos/falsos positivos,
    - demonstrando entendimento do contexto da aplicação.
## 4. Entrega e Penalidades
---
- A entrega deve ser feita obrigatoriamente em formato **PDF** via Moodle.
    - O sistema não permitirá envio em outro formato.
- Trabalhos genéricos ou que apresentem pipelines que claramente não foram executados no código do aluno terão nota zero.
- Trabalhos entregues com atraso sofrerão penalização de 50% da nota, independentemente do tempo de atraso.