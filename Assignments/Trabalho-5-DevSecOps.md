<div class="image-pair" style="text-align: center; display: flex; margin: 0 0; gap: 60px;">
  <div class="image-container">
    <img src="Assignments/images/UFSC.png" alt="UFSC" style="flex: 1;width: 100%;   height: 150px;">
  </div>
  <div>
    <p>Universidade Federal de Santa Catarina<br>Centro Tecnológico<br>Departamento de Informática e Estatística<br>Ciência da Computação<br>INE5429 - Segurança em Computação</p>
  </div>
  <div class="image-container">
    <img src="Assignments/images/CTC.png" alt="CTC" style="flex: 1;width: 100%;   height: 150px;">
  </div>
</div>
<div>
<h1 style="text-align: center">Análise de Pipeline de DevSecOps</h1>
<p style="text-align: center"> Maykon Marcos Junior</p>
</div>

<div style="page-break-after: always;">
    <p style="text-align: center">Florianópolis<br>2026</p>
</div>

# 1. Descrição do Sistema e Ferramental
---
## 1.1 — Contexto e Propósito do Sistema
---
O **Concil-IA** é uma plataforma web acadêmica desenvolvida para apoiar conciliadores jurídicos na estimativa de valores de indenização em processos envolvendo danos morais.
O sistema disponibiliza um modelo de inteligência artificial treinado para, a partir dos detalhes de casos jurídicos anteriores, predizer a probabilidade e o valor estimado de uma indenização — auxiliando na tomada de decisão durante audiências de conciliação e negociações extrajudiciais.

O contexto de uso é acadêmico-profissional: o site reúne informações sobre o projeto de pesquisa e seus membros, ao mesmo tempo em que oferece acesso direto ao modelo preditivo.
Por sua natureza de ferramenta de suporte à decisão jurídica, a integridade e disponibilidade da API de predição são críticas — resultados incorretos ou indisponíveis impactam diretamente o processo de negociação em andamento.

As funcionalidades principais do sistema são:

1. **Apresentação do projeto:** disponibilização de informações sobre o projeto de pesquisa, metodologia utilizada e os pesquisadores envolvidos.
2. **Filtragem preliminar de casos:** identificação de casos em que a probabilidade de obtenção de indenização por danos morais é estatisticamente baixa, evitando predições sem fundamento.
3. **Predição de valor de indenização:** inferência, via modelo de aprendizado de máquina, do valor estimado de indenização com base nas características do caso fornecidas pelo usuário.
4. **Explicabilidade dos resultados:** apresentação, por meio da biblioteca SHAP (_SHapley Additive exPlanations_), dos fatores que mais influenciaram o resultado da predição, tornando o modelo interpretável para o usuário final.

O sistema não possui controle de acesso por perfil de usuário. O único mecanismo de proteção de entrada é um CAPTCHA, implementado para mitigar abusos automatizados ao endpoint de predição.

## 1.2 — Arquitetura do Sistema
---
O Concil-IA adota uma **arquitetura cliente-servidor**, composta por dois serviços independentes, cada um executando em seu próprio container Docker:

- **Serviço `web` (frontend):** aplicação _Single Page Application_ (SPA) desenvolvida em React com TypeScript e estilizada com TailwindCSS. Responsável pela interface do usuário, coleta dos dados do caso e exibição dos resultados e gráficos de explicabilidade.
- **Serviço `api` (backend):** API REST desenvolvida em Python com o framework Flask, servida pelo WSGI Gunicorn. Concentra a lógica de negócio, o pré-processamento dos dados e a execução dos modelos de aprendizado de máquina (scikit-learn) e de explicabilidade (SHAP).

O fluxo de dados segue o seguinte caminho: o usuário interage com a interface React, que realiza requisições HTTP para a API Flask.
A API processa os parâmetros do caso, executa a inferência no modelo pré-treinado (carregado em memória via `joblib`) e retorna o valor estimado de indenização juntamente com os valores SHAP calculados.
O frontend renderiza os resultados e um gráfico de explicabilidade gerado via Matplotlib/SHAP.

O sistema **não possui banco de dados persistente**: as requisições são completamente _stateless_ e o modelo é carregado em memória no momento da inicialização do container da API.
Não há integração com filas de mensagens, sistemas de cache ou serviços externos além do CAPTCHA do Google (`react-google-recaptcha`).
```mermaid
graph LR
    subgraph A[API:5000]
        B[ML Model]
    end
    C[WEB:3000] --HTTP--> A
```
---
## 1.3 — Stack Tecnológico
---
### 1.3.1 — Backend
---

|Componente|Tecnologia|
|---|---|
|Linguagem|Python 3.10|
|Framework web|Flask 3.0.3|
|Servidor WSGI|Gunicorn 23.0.0|
|Serialização|Werkzeug 3.0.3 / Jinja2 3.1.4|
|Banco de dados|Não aplicável (sistema stateless)|
|ORM / Query builder|Não aplicável|
|CORS|Flask-Cors 4.0.1|

**Dependências de terceiros relevantes (backend):**

|Pacote|Versão|Propósito|
|---|---|---|
|`scikit-learn`|1.6.1|Framework principal do modelo preditivo de ML|
|`shap`|0.47.2|Cálculo de valores SHAP para explicabilidade do modelo|
|`numpy`|2.2.5|Operações matriciais e vetoriais|
|`pandas`|2.2.3|Manipulação e pré-processamento dos dados de entrada|
|`scipy`|1.14.0|Utilitários estatísticos usados pelo scikit-learn|
|`joblib`|1.4.2|Serialização e carregamento do modelo treinado em disco|
|`matplotlib`|3.8.4|Geração dos gráficos SHAP retornados ao frontend|
|`pillow`|10.3.0|Processamento de imagens geradas pelo matplotlib/SHAP|
|`Flask-Cors`|4.0.1|Habilitação de CORS para requisições cross-origin do React|
|`itsdangerous`|2.2.0|Assinatura segura de tokens internos do Flask|

### 1.3.2 — Frontend
---


|Componente|Tecnologia|
|---|---|
|Linguagem|TypeScript 4.9.5|
|Framework|React 18.3.1|
|Estilização|TailwindCSS 3.4.7|
|Roteamento|React Router DOM 7.6.0|
|Componentes UI|Material UI (@mui/icons-material 7.1.0, @emotion)|
|CAPTCHA|react-google-recaptcha 3.1.0|
|Bundler|react-scripts 5.0.1 (Create React App)|
|Gerenciador|npm|

### 1.3.3 — Banco de Dados
---
O sistema **não utiliza banco de dados**.
A arquitetura é intencionalmente _stateless_: o modelo de ML é serializado em arquivo e carregado na memória da API durante a inicialização do container.
Cada requisição de predição é processada de forma independente, sem persistência de dados entre sessões.
Essa decisão de projeto elimina uma superfície de ataque inteira (injeção SQL, exposição de dados pessoais em banco), mas concentra a criticidade de segurança no endpoint de inferência da API.

## 1.4 — Infraestrutura como Código (IaC)

### 1.4.1 — Containerização

Ambos os serviços da aplicação são containerizados com Docker.
As imagens base foram selecionadas com foco em leveza:

- **API (`./api/Dockerfile`):** parte da imagem `python:3.10-slim`, que omite ferramentas de compilação e documentação desnecessárias em produção, reduzindo a superfície de ataque do container.
- **Web (`./web/Dockerfile`):** parte da imagem `node:18-alpine`, baseada em Alpine Linux, que minimiza o número de pacotes do sistema operacional presentes na imagem final.

A orquestração local dos serviços é definida no arquivo `docker-compose.yml` na raiz do repositório, com a seguinte estrutura:

```yaml
services:
  api:
    container_name: api
    build:
      context: ./api
    ports:
      - "5000:5000"
    environment:
      - FLASK_APP=main.py

  web:
    container_name: web
    build:
      context: ./web
    ports:
      - "3000:3000"
    depends_on:
      - api
```

O serviço `web` declara dependência do serviço `api` (`depends_on`), garantindo que a API esteja inicializada antes do frontend tentar realizar requisições.
A API expõe a porta `5000` e o frontend a porta `3000`, ambos mapeados diretamente para o host.

### 1.4.2 — Terraform

O projeto **não utiliza Terraform**. Não há infraestrutura em nuvem provisionada por código — o sistema é executado localmente via Docker Compose, sem dependência de provedores como AWS, GCP ou Azure.
Para fins de análise de IaC, a ferramenta Checkov foi aplicada sobre os artefatos disponíveis: `Dockerfile` da API, `Dockerfile` do frontend e `docker-compose.yml`.

### 1.4.3 — Kubernetes

O projeto **não utiliza Kubernetes** e não possui manifestos de orquestração (`.yaml` de Deployment, Service ou Ingress).
O framework `kubernetes` foi incluído na configuração do Checkov por precaução e para demonstrar cobertura ampla da ferramenta; contudo, por ausência de arquivos relevantes, nenhuma verificação de Kubernetes foi efetivamente executada.

---

## 1.5 — Plataforma de CI/CD e Ferramental de Segurança

A pipeline de segurança foi implementada com **GitHub Actions**, configurada no arquivo `.github/workflows/devsecops.yml`.
O repositório original do projeto utilizava GitLab CI no `códigos.ufsc.br`; para este trabalho, o código foi migrado para um repositório GitHub privado, onde a pipeline DevSecOps foi integrada e executada.
O pipeline é disparado automaticamente a cada `push` em qualquer branch e a cada `pull_request` direcionado à branch `main`, além de suportar execução manual via `workflow_dispatch`.

O repositório é **privado** (necessário para o projeto) e, portanto, não possui URL pública para referência direta.
As evidências de execução são apresentadas por meio de capturas de tela dos jobs e dos artefatos gerados, na Seção 2 deste relatório.

A tabela a seguir descreve cada etapa de segurança, a ferramenta utilizada e a justificativa técnica da escolha:

|#|Etapa exigida|Ferramenta|Referência na Action|Justificativa|
|---|---|---|---|---|
|1|Secret Detection|**GitLeaks**|`gitleaks/gitleaks-action@v2`|Padrão de mercado para detecção de segredos em histórico git. A opção `fetch-depth: 0` garante varredura integral de todos os commits, não apenas o mais recente.|
|2|SAST|**Semgrep**|Imagem Docker `semgrep/semgrep` (latest)|Ferramenta agnóstica de linguagem com suporte nativo a Python e TypeScript. Rulesets públicos baseados no OWASP Top 10 eliminam a necessidade de configuração manual de regras.|
|3|SCA|**Trivy**|`aquasecurity/trivy-action@master`|Detecta CVEs em múltiplos ecossistemas de pacotes (pip e npm) em um único scan de filesystem. Gera também o SBOM no formato CycloneDX como subproduto da análise.|
|4|IaC Scanning|**Checkov**|`bridgecrewio/checkov-action@master` (v4)|Cobre simultaneamente Dockerfile, docker-compose e manifestos de orquestração em uma única execução, sem necessidade de ferramentas separadas por tipo de artefato.|
|5|DAST|**OWASP ZAP**|`zaproxy/action-baseline@v0.15.0`|Ferramenta de referência para testes dinâmicos de segurança. O modo _baseline scan_ é adequado para CI/CD: realiza uma varredura passiva e ativa não-destrutiva, compatível com ambientes de staging efêmeros.|

> **Nota sobre versões:** as Actions do Semgrep e do Trivy utilizam a referência `latest`/`master`, sem pinagem de versão semântica. As versões exatas executadas são determináveis nos logs da Action, em `Set up job → Runner Image`, e estão disponíveis nos artefatos de execução apresentados na Seção 2.

### Rulesets do SAST (Semgrep)

Os seguintes rulesets foram habilitados para cobrir o stack Python + TypeScript do projeto:

|Ruleset|Cobertura principal|
|---|---|
|`p/owasp-top-ten`|Regras gerais mapeadas para as 10 categorias do OWASP Top 10|
|`p/python`|Padrões inseguros específicos do ecossistema Python/Flask|
|`p/javascript`|Padrões inseguros em JavaScript (base do TypeScript compilado)|
|`p/typescript`|Padrões inseguros específicos de TypeScript|
|`p/secrets`|Credenciais, tokens e chaves hardcoded no código-fonte|
|`p/sql-injection`|Construção insegura de queries SQL (aplicável mesmo sem ORM)|
|`p/xss`|Renderização insegura de dados não sanitizados no frontend|

### Frameworks do IaC Scanning (Checkov)

|Framework|Artefatos analisados|Presente no repositório|
|---|---|---|
|`dockerfile`|`./api/Dockerfile`, `./web/Dockerfile`|✓ Sim|
|`docker_compose`|`./docker-compose.yml`|✓ Sim|
|`kubernetes`|Manifestos `.yaml` de orquestração|✗ Não (nenhum achado)|
|`github_actions`|`.github/workflows/devsecops.yml`|✓ Sim|

### Configuração do DAST (OWASP ZAP)

O OWASP ZAP foi executado no modo _baseline scan_ contra a interface web do sistema (`http://localhost:3000`), subida via `docker compose up --build` durante o job. O arquivo `.zap/rules.tsv` foi utilizado para suprimir alertas estruturalmente irrelevantes no contexto de ambiente CI sem TLS, como a ausência do header `Strict-Transport-Security` — comportamento esperado em conexões HTTP locais — e o header `Cookie without Secure Flag`, igualmente inaplicável sem HTTPS.

# 2. Resultados da Execução
---
A Figura 1 apresenta a execução completa da pipeline DevSecOps configurada para o projeto Concil-IA, composta por cinco jobs independentes executados em sequência no ambiente GitHub Actions. Todos os jobs foram concluídos com sucesso, produzindo relatórios de segurança para cada categoria de análise exigida.

![](Assignments/images/P01.png)
> _Figura 1 — Execução completa da pipeline DevSecOps. Os cinco jobs cobrem, respectivamente: detecção de segredos, análise estática (SAST), composição de software (SCA), infraestrutura como código (IaC) e análise dinâmica (DAST)._


A duração total do pipeline foi de aproximadamente 6,75 minutos, com o job de DAST sendo o mais demorado (4 minutos), uma vez que inclui o build das imagens Docker, a inicialização dos containers e a varredura ativa pelo ZAP.

![](Assignments/images/P02.png) 
> _Figura 2 — Artefatos gerados pelo pipeline. Cada job produziu um relatório em formato estruturado (JSON, SARIF ou HTML), disponível para download e utilizado como base para as análises das Seções 3 e 4 deste relatório._

## 2.1 Job 1 — Secret Detection (GitLeaks)
---
O Job 1 executou a varredura de segredos sobre o histórico completo do repositório utilizando o **GitLeaks v2** (`gitleaks/gitleaks-action@v2`). A configuração `fetch-depth: 0` no step de checkout garante que todos os commits sejam analisados — não apenas o commit mais recente — cobrindo eventuais credenciais que tenham sido introduzidas e posteriormente removidas do código.

![](Assignments/images/P03.png)
> _Figura 3 — Checkout configurado com `fetch-depth: 0`, assegurando que o GitLeaks analise o histórico integral de commits do repositório._

O GitLeaks varreu apenas 1 commit (já que o histórico foi refeito para esse trabalho). O resultado da varredura indicou nenhuma ocorrência de segredo.

![](Assignments/images/P04.png)
> _Figura 4 — Saída do GitLeaks ao final da varredura. Nenhum segredo foi detectado no histórico do repositório._

O relatório gerado em formato SARIF foi publicado como artefato (`01-secret-detection-report`) e enviado à aba **Security → Code scanning** do repositório GitHub, permitindo rastreamento centralizado dos achados.

## 2.2 Job 2 — SAST (Semgrep)
---
O Job 2 realizou a análise estática do código-fonte utilizando o **Semgrep**, executado a partir da imagem Docker oficial `semgrep/semgrep`.
A análise cobriu todo o código Python da API Flask e o código TypeScript/JavaScript do frontend React.

![](Assignments/images/P05.png)
> _Figura 5 — Carregamento dos rulesets pelo Semgrep. Foram habilitados 7 conjuntos de regras cobrindo as categorias OWASP Top 10, padrões inseguros específicos de Python e TypeScript, credenciais hardcoded, SQL injection e XSS._

O Semgrep analisou 61 arquivos, aplicando 586 regras.
Ao final da varredura, foram identificados 4 findings, bloqueantes.

![](Assignments/images/P06.png)
> _Figura 6 — Resultado da análise estática pelo Semgrep. Os findings identificados são analisados individualmente nas Seções 3 e 4, com distinção entre falsos positivos e vulnerabilidades reais._

Os relatórios em formato JSON (`semgrep-report.json`) e texto (`semgrep-summary.txt`) foram salvos como artefato `02-sast-semgrep-report` para análise detalhada.
## 2.3 Job 3 — SCA (Trivy)
---
O Job 3 executou a análise de composição de software utilizando o **Trivy** (`aquasecurity/trivy-action@master`), varrendo o sistema de arquivos do repositório em busca de vulnerabilidades conhecidas nas dependências de terceiros. O scan cobriu os ecossistemas **pip** (backend Python, `requirements.txt`) e **npm** (frontend React, `package.json`).

| Library    | Installed | Fixed Version   | Severity     | CVEs                                                                           |
| ---------- | --------- | --------------- | ------------ | ------------------------------------------------------------------------------ |
| Flask      | 3.0.3     | 3.1.3           | Low          | CVE-2026-27205                                                                 |
| Flask-Cors | 4.0.1     | 4.0.2 / 6.0.0   | High, Medium | CVE-2024-6221, CVE-2024-6839, CVE-2024-6844, CVE-2024-6866                     |
| Jinja2     | 3.1.4     | 3.1.5 / 3.1.6   | Medium       | CVE-2024-56201, CVE-2024-56326, CVE-2025-27516                                 |
| Werkzeug   | 3.0.3     | 3.0.6–3.1.6     | Medium       | CVE-2024-49766, CVE-2024-49767, CVE-2025-66221, CVE-2026-21860, CVE-2026-27199 |
| Pillow     | 10.3.0    | 12.1.1 / 12.2.0 | High, Medium | CVE-2026-25990, CVE-2026-40192, CVE-2026-42311, CVE-2026-42308, CVE-2026-42310 |
> _Tabela 1 - Dependências da API (Python)_

| Library                                  | Installed Version(s) | Severity       | Vulnerability                                                                                           |
| ---------------------------------------- | -------------------- | -------------- | ------------------------------------------------------------------------------------------------------- |
| @babel/core                              | 7.25.2               | LOW            | Arbitrary File Read via sourceMappingURL Comment                                                        |
| @babel/plugin-transform-modules-systemjs | 7.25.0               | HIGH           | Babel Compiler Vulnerability (CVE-2026-44728)                                                           |
| @tootallnate/once                        | 1.1.2                | LOW            | Denial of Service due to incorrect control flow scoping                                                 |
| ajv                                      | 6.12.6, 8.17.1       | MEDIUM         | ReDoS via $data reference                                                                               |
| brace-expansion                          | 1.1.11, 2.0.1        | MEDIUM, LOW    | Denial of Service via zero-step brace patterns; ReDoS in expand()                                       |
| fast-uri                                 | 3.0.1                | HIGH           | Path Traversal; URI Authority Bypass                                                                    |
| flatted                                  | 3.3.1                | HIGH           | Unbounded Recursion DoS; Prototype Pollution leading to RCE                                             |
| follow-redirects                         | 1.15.6               | MEDIUM         | Authentication Header Leakage Across Redirects                                                          |
| form-data                                | 3.0.1                | CRITICAL, HIGH | Unsafe Random Function; Multipart Stream Vulnerability                                                  |
| glob                                     | 10.4.5               | HIGH           | Command Injection via Malicious Filenames                                                               |
| http-proxy-middleware                    | 2.0.9                | MEDIUM         | Host Header Routing Bypass                                                                              |
| js-yaml                                  | 3.14.1, 4.1.0        | MEDIUM         | Prototype Pollution; Quadratic Complexity DoS                                                           |
| jsonpath                                 | 1.1.1                | HIGH, MEDIUM   | Arbitrary Code Execution; Prototype Pollution                                                           |
| launch-editor                            | 2.8.0                | HIGH, MEDIUM   | Arbitrary Command Execution; NTLM Hash Disclosure                                                       |
| lodash                                   | 4.17.21              | HIGH, MEDIUM   | Arbitrary Code Execution; Prototype Pollution                                                           |
| minimatch                                | 3.1.2, 5.1.6, 9.0.5  | HIGH           | DoS via Glob Patterns; Recursive Backtracking; Catastrophic Backtracking                                |
| node-forge                               | 1.3.1                | MEDIUM         | Interpretation Conflict; ASN.1 Recursion; Signature Forgery; Auth Bypass; Certificate Validation Bypass |
| nth-check                                | 1.0.2                | HIGH           | Inefficient Regular Expression Complexity                                                               |
| on-headers                               | 1.0.x                | LOW            | HTTP Response Header Manipulation                                                                       |
| path-to-regexp                           | 0.1.12               | HIGH           | Denial of Service via Catastrophic Backtracking                                                         |
| picomatch                                | 2.3.1                | HIGH, MEDIUM   | ReDoS via Extglob Patterns; Method Injection                                                            |
| postcss                                  | 7.0.39, 8.4.40       | HIGH           | Improper Input Validation; Cross-Site Scripting                                                         |
| qs                                       | 6.13.0               | MEDIUM, LOW    | DoS via Array Parsing; TypeError DoS; ArrayLimit Bypass                                                 |
| react-router                             | 7.6.0                | HIGH, MEDIUM   | XSS, SSR XSS, Open Redirect, CSRF, DoS, Arbitrary Constructor Invocation                                |
| rollup                                   | 2.79.2               | HIGH           | Remote Code Execution via Path Traversal                                                                |
| serialize-javascript                     | 4.0.0, 6.0.2         | HIGH, MEDIUM   | RCE via RegExp.flags Serialization; Serialization DoS                                                   |
| shell-quote                              | 1.8.1                | CRITICAL       | Arbitrary Code Execution via Command Injection                                                          |
| svgo                                     | 2.8.0                | HIGH           | XML Entity Expansion DoS                                                                                |
| underscore                               | 1.12.1               | HIGH           | DoS via Recursive Data Structures                                                                       |
| uuid                                     | 8.3.2                | MEDIUM         | Out-of-Bounds Write                                                                                     |
| webpack                                  | 5.99.8               | LOW            | allowedUris Bypass via Redirects/Userinfo                                                               |
| webpack-dev-server                       | 4.15.2               | MEDIUM         | Information Exposure; HMR WebSocket Interception                                                        |
| ws                                       | 7.5.10, 8.18.0       | HIGH, MEDIUM   | Memory Disclosure; WebSocket Security Issues                                                            |
| yaml                                     | 1.10.2, 2.5.0        | HIGH           | Denial of Service via Deeply Nested Documents                                                           |
> _Tabela 2 - Dependências Críticas ou de Alta prioridade Web (Node.js)_

![](Assignments/images/P07.png)
_Figura 7 — Logs do Trivy SCA. Cada linha das tabelas 1 e 2 representa uma dependência com vulnerabilidade conhecida, acompanhada do identificador CVE, nível de severidade (CVSS) e versão corrigida disponível._

|Target|Ecosystem|Total|Critical|High|Medium|Low|
|---|---|--:|--:|--:|--:|--:|
|`api/requirements.txt`|pip|18|0|4|13|1|
|`web/package-lock.json`|npm|85|2|41|34|8|
|**Total**|—|**103**|**2**|**45**|**47**|**9**|
> _Tabela 3 - Resumo das Vulnerabilidades_
O Trivy identificou 103 vulnerabilidades no total, distribuídas entre: CRITICAL (2), HIGH (45), MEDIUM (47) e LOW (9). As dependências com maior concentração de vulnerabilidades foram `react-router`, `node-forge`, `minimatch`, `pillow`, `scikit-learn`, `Werkzeug`, entre outras.

![](Assignments/images/P08.png)
> _Figura 8 — Geração do SBOM (Software Bill of Materials) em formato CycloneDX, catalogando todas as dependências diretas e transitivas do projeto. O arquivo `sbom-cyclonedx.json` foi publicado como subproduto do job SCA._

Os três artefatos do job — tabela textual, relatório JSON e SBOM CycloneDX — foram consolidados no artefato `03-sca-trivy-report`.
A análise crítica dos CVEs encontrados, com distinção entre riscos reais e falsos positivos contextuais, é apresentada nas Seções 3 e 4.
## 2.4 Job 4 — IaC Scanning (Checkov)
---
O Job 4 analisou os artefatos de infraestrutura como código do projeto utilizando o **Checkov v4** (`bridgecrewio/checkov-action@master`). A varredura cobriu os seguintes arquivos e frameworks:

- `./api/Dockerfile` e `./web/Dockerfile` → framework `dockerfile`
- `./docker-compose.yml` → framework `docker_compose`
- `./.github/workflows/devsecops.yml` → framework `github_actions`
- Manifestos Kubernetes → framework `kubernetes` _(nenhum arquivo encontrado; zero checks executados para este framework)_

![](Assignments/images/P09.png)
> _Figura 9 — Resultado consolidado do Checkov IaC scan. O sumário apresenta o total de verificações executadas, separadas por resultado: aprovadas, reprovadas e suprimidas. A proporção entre passed e failed fornece uma visão geral da maturidade de segurança da infraestrutura do projeto._

O Checkov executou 119 verificações no total: 115 aprovadas (Passed), 4 reprovadas (Failed) e 0 suprimidas (Skipped).
As falhas concentraram-se principalmente em configurações dos Dockerfiles, como ausência de usuário não-root e healthcheck.

![](Assignments/images/P10.png)
> _Figura 10 — Exemplos de verificações reprovadas pelo Checkov. Cada item indica o código da política violada (ex: `CKV_DOCKER_8`), a descrição da falha e o arquivo onde ela ocorre. A  análise de quais falhas representam riscos reais no contexto do Concil-IA é realizada nas Seções 3 e 4._

O relatório completo em formato JSON (`checkov-report.json`) foi publicado como artefato `04-iac-checkov-report`, contendo o resultado detalhado de cada verificação individual.
## 2.5 Job 5 — DAST (OWASP ZAP)
---
O Job 5 executou a análise dinâmica de segurança contra a aplicação Concil-IA em execução, utilizando o **OWASP ZAP** no modo _baseline scan_ (`zaproxy/action-baseline@v0.15.0`).
O job iniciou os dois containers do projeto via `docker compose up --build` antes da varredura e os encerrou ao final, garantindo um ambiente efêmero e reproduzível.

![](Assignments/images/P11.png)
> _Figura 11 — Inicialização bem-sucedida do ambiente de staging pelo docker-compose. Os containers `api` (porta 5000) e `web` (porta 3000) foram inicializados e o health check confirmou que a aplicação estava respondendo antes do início da varredura ZAP._

O OWASP ZAP realizou uma varredura passiva e ativa contra `http://localhost:3000`, explorando ___ URLs descobertas durante a fase de spider e realizando ___ requisições durante o scan ativo.

![](Assignments/images/P12.png)
> _Figura 12 — Resultado da execução do OWASP ZAP Baseline Scan. A contagem final exibida no log classifica cada regra verificada como PASS (sem ocorrências), WARN (ocorrências detectadas, configuradas como aviso) ou FAIL (configuradas para bloquear o pipeline)._

O relatório HTML gerado pelo ZAP apresenta uma visão consolidada dos alertas classificados por nível de risco, conforme exibido na Figura 13.

![](Assignments/images/P13.png)
> _Figura 13 — Relatório HTML do OWASP ZAP. O sumário classifica os alertas em quatro níveis de risco: High (vermelho), Medium (laranja), Low (amarelo) e Informational (azul). Foram identificados 15 alertas distintos, totalizando 39 instâncias._

A Figura 14 detalha um alerta representativo identificado pelo ZAP, ilustrando o nível de informação fornecido pela ferramenta para cada ocorrência.

![](Assignments/images/P14.png)
> _Figura 14 — Detalhe do alerta "___Content Security Policy (CSP) Header Not Set___" identificado pelo OWASP ZAP. O relatório fornece a descrição técnica da vulnerabilidade, a URL afetada, a evidência coletada e a solução recomendada._

Os artefatos completos do DAST — relatório HTML e JSON — foram publicados pelo próprio job como `05-dast-zap-report`.
A classificação dos alertas entre falsos positivos contextuais e vulnerabilidades reais é apresentada nas Seções 3 e 4.
## 2.6 — Sumário das Evidências

| #   | Ferramenta | Prints   | Artefato gerado              | Achados (total) |
| --- | ---------- | -------- | ---------------------------- | --------------- |
| 1   | GitLeaks   | P03, P04 | `01-secret-detection-report` | 0               |
| 2   | Semgrep    | P05, P06 | `02-sast-semgrep-report`     | 4               |
| 3   | Trivy SCA  | P07, P08 | `03-sca-trivy-report`        | 103             |
| 4   | Checkov    | P09, P10 | `04-iac-checkov-report`      | 4               |
| 5   | OWASP ZAP  | P11–P14  | `05-dast-zap-report`         | 15              |
> **Nota:** os números de achados desta tabela incluem tanto os alertas confirmados como vulnerabilidades reais (tratados na Seção 4) quanto os falsos positivos contextuais (analisados e descartados na Seção 3).
# 3. Análise de Falsos Positivos e Alertas Irrelevantes
---
A execução da pipeline DevSecOps produziu alertas provenientes das ferramentas Semgrep, Trivy, Checkov e OWASP ZAP (uma vez que a ferramenta GitLeaks não encontrou falhas).
Embora todos os achados mereçam avaliação inicial, parte deles não representa risco real para o contexto específico do projeto ou possui impacto reduzido devido à arquitetura e ao ambiente de execução adotados.
## 3.1 — Alertas do Semgrep
---
O Semgrep identificou quatro ocorrências:
- Execução da aplicação Flask com `debug=True`.
- Uso de `host='0.0.0.0'`.
- Ausência de usuário não privilegiado nos Dockerfiles da API
- Ausência de usuário não privilegiado nos Dockerfiles do frontend.

Os dois primeiros alertas podem ser considerados falsos positivos contextuais. O código utiliza:

```python
app.run(debug=True, host='0.0.0.0')
```

A configuração é típica de ambiente de desenvolvimento e necessária para permitir acesso ao serviço durante testes automatizados e execução em containers.
O risco associado ao modo debug só se materializa quando a aplicação é implantada em produção.
Como o ambiente analisado corresponde ao ciclo de desenvolvimento e validação da pipeline, esses alertas não representam uma vulnerabilidade efetiva da aplicação em produção.

Já a execução dos containers como usuário root não é exatamente um falso positivo, mas possui impacto limitado neste cenário porque os containers são descartáveis, executados em ambiente isolado e sem acesso privilegiado ao host. Ainda assim, trata-se de uma melhoria recomendada para alinhamento às boas práticas de segurança.

## 3.2 — Alertas do Trivy (SCA)
---
O Trivy reportou 103 vulnerabilidades em dependências Python e JavaScript, sendo 18 em bibliotecas Python e 85 em pacotes NPM.

Parte dessas vulnerabilidades pode ser considerada não explorável no contexto atual:
### 3.2.1 — Vulnerabilidades do Jinja2
---
As CVEs identificadas em Jinja2 estão relacionadas a **sandbox breakout**.

Essas falhas dependem da utilização explícita do mecanismo de sandbox do Jinja e da renderização de templates controlados por usuários. Como o projeto não implementa um ambiente de templates sandbox nem permite que usuários enviem templates arbitrários, a exploração prática é improvável.
### 3.2.2 — Vulnerabilidades do Werkzeug específicas para Windows
---
Foram detectadas diversas falhas associadas ao tratamento de caminhos e nomes especiais de dispositivos Windows.

O ambiente analisado utiliza containers Linux (`python:3.10-slim` e `node:18-alpine`), tornando essas vulnerabilidades específicas do Windows não aplicáveis ao cenário de execução do projeto. Portanto, podem ser classificadas como falsos positivos contextuais.
### 3.2.3 — Vulnerabilidades do Pillow
---
As vulnerabilidades reportadas para Pillow envolvem processamento de formatos específicos como PSD, FITS, PDFs maliciosos e fontes especialmente construídas.

Caso a aplicação não aceite upload desses formatos nem realize processamento de imagens fornecidas por usuários externos, o vetor de ataque torna-se inexistente. Nessa situação, apesar de a dependência estar vulnerável, o risco real é reduzido.
## 3.3 — Alertas do Checkov
---
A análise do Checkov produziu diversos resultados relacionados ao workflow GitHub Actions, incluindo verificações como:
- Suspicious use of curl with secrets.
- Shell Injection.
- Reverse Shell via Netcat.
- Allow Unsecure Commands.

Entretanto, os trechos analisados correspondem a comandos legítimos da pipeline, como:
- Execução do Trivy.    
- Upload de artefatos.    
- Verificação de saúde da aplicação via `curl`.    
- Execução do OWASP ZAP.    

Nesses casos, o mecanismo de detecção do Checkov aplica regras genéricas baseadas em padrões textuais.
A simples presença de comandos `curl`, etapas de upload ou scripts shell não caracteriza comportamento malicioso.
Como não há interpolação de segredos, comandos dinâmicos controlados pelo usuário ou conexões para hosts externos suspeitos, esses alertas podem ser classificados como falsos positivos.

## 3.4 — Alertas do OWASP ZAP
---
A maior parte dos achados do ZAP refere-se à ausência de cabeçalhos HTTP de endurecimento (hardening), como CSP, X-Frame-Options, Cross-Origin-Embedder-Policy, Cross-Origin-Opener-Policy e Permissions Policy. O relatório foi executado contra uma instância local acessada em `http://localhost:3000`, sem exposição pública e utilizada apenas para testes automatizados.

Os seguintes alertas podem ser considerados de baixa relevância no contexto avaliado:
- **Content Security Policy (CSP) Header Not Set**
- **Missing Anti-clickjacking Header**
- **Cross-Origin-Embedder-Policy Header Missing or Invalid**
- **Cross-Origin-Opener-Policy Header Missing or Invalid**
- **Cross-Origin-Resource-Policy Header Missing or Invalid**
- **Permissions Policy Header Not Set**
- __Sec-Fetch-_ Headers Missing_*
- **Storable and Cacheable Content**
- **Modern Web Application**
- **Base64 Disclosure**

Esses alertas não indicam vulnerabilidades exploráveis diretamente.
Eles apontam a ausência de mecanismos adicionais de proteção no navegador ou características normais de aplicações web modernas.
Em um ambiente acadêmico ou de demonstração executado localmente, sem autenticação sensível, usuários externos ou exposição à Internet, o risco prático é muito reduzido.

Além disso, alguns recursos analisados são arquivos estáticos como `robots.txt`, `sitemap.xml` e imagens (`logo192.png`), para os quais a ausência desses cabeçalhos possui impacto mínimo.
## 3.5 — Conclusão
---
Os alertas identificados pelas ferramentas refletem uma abordagem conservadora de análise de segurança. Os principais falsos positivos ou alertas de baixa relevância estão associados a:
- Cabeçalhos HTTP ausentes em ambiente local de testes (OWASP ZAP).    
- Configurações de desenvolvimento do Flask (`debug=True` e `0.0.0.0`) detectadas pelo Semgrep.    
- Vulnerabilidades dependentes de funcionalidades não utilizadas (Jinja2).    
- Vulnerabilidades específicas do sistema operacional Windows em ambiente Linux (Werkzeug).    
- Falhas em bibliotecas que exigem processamento de formatos de arquivos não utilizados pela aplicação (Pillow).    
- Regras heurísticas do Checkov aplicadas a comandos legítimos do GitHub Actions.    

Esses achados não devem ser ignorados permanentemente, mas podem ser priorizados abaixo das vulnerabilidades efetivamente exploráveis e diretamente relacionadas ao fluxo de negócio da aplicação.

# 4. Identificação e Correção de Falhas Reais
---
Durante a execução da pipeline DevSecOps foram identificadas vulnerabilidades reais que apresentam risco médio ou alto para a aplicação e sua infraestrutura.
Diferentemente dos falsos positivos discutidos anteriormente, estes achados podem ser efetivamente explorados em cenários plausíveis e, portanto, devem ser tratados como prioridade.
## 4.1. Dependência Flask-CORS Vulnerável (Alta Severidade)
---
O Trivy identificou duas vulnerabilidades na biblioteca **Flask-CORS 4.0.1**, utilizada pela API Python:

|CVE|Severidade|Versão Corrigida|
|---|---|---|
|CVE-2024-6221|HIGH|4.0.2|
|CVE-2024-6839|MEDIUM|6.0.0|
A CVE-2024-6221 permite contornar determinadas restrições de CORS por meio da manipulação de cabeçalhos HTTP especialmente construídos.
Já a CVE-2024-6839 está relacionada a falhas na validação de expressões regulares utilizadas para definição das origens permitidas.
### 4.1.1 — Impacto
---
Uma configuração vulnerável de CORS pode permitir que aplicações externas realizem requisições não autorizadas à API utilizando o navegador da vítima, expondo dados ou funcionalidades que deveriam estar restritos.
### 4.1.2 — Correção
---
A correção consiste na atualização da dependência para uma versão sem vulnerabilidades conhecidas:

```txt
Flask-Cors==6.0.0
```

Além da atualização, recomenda-se restringir explicitamente as origens autorizadas:

```python
CORS(app, origins=["https://meu-dominio.com"])
```

Isso reduz significativamente a superfície de ataque relacionada a Cross-Origin Resource Sharing.
## 4.2 — Vulnerabilidades no React Router (Média e Alta Severidade)
---
O Trivy detectou múltiplas vulnerabilidades na biblioteca **react-router**, incluindo:
- CVE-2025-68470 – Open Redirect    
- CVE-2026-22030 – CSRF em processamento de ações    
- CVE-2026-33244 – Cross-Site Scripting (XSS)    
- CVE-2026-40181 – Open Redirect via URLs manipuladas    
### 4.2.1 — Impacto
---
Essas falhas podem permitir:
- Redirecionamento de usuários para sites maliciosos;    
- Execução de scripts arbitrários no navegador (XSS);    
- Exploração de ações autenticadas por meio de requisições forjadas (CSRF).    

Em aplicações web que processam autenticação ou dados pessoais, essas vulnerabilidades representam risco significativo.
### 4.2.2 — Correção
---
Deve ser realizada a atualização da biblioteca para uma versão corrigida:

```json
{
  "react-router": "^7.14.1"
}
```

Também implementada a validação de URLs antes de redirecionamentos:

```javascript
const allowedDomains = ["meusite.com"];

if (allowedDomains.includes(url.hostname)) {
    navigate(url.pathname);
}
```

## 4.3 — Vulnerabilidade de Execução Remota de Código no Rollup
---
A análise de dependências identificou a vulnerabilidade **CVE-2026-27606** na biblioteca **Rollup 2.79.2**, classificada como HIGH.
A falha está associada a Path Traversal que pode resultar em execução remota de código durante processos de build.
### 4.3.1 — Impacto
---
Embora o Rollup seja utilizado principalmente durante a compilação do frontend, um atacante que consiga introduzir artefatos maliciosos na cadeia de build pode comprometer o ambiente de CI/CD e produzir versões adulteradas da aplicação.
### 4.3.2 — Correção
---
Atualização da dependência para versão corrigida:

```json
{
  "rollup": "^4.59.0"
}
```

Também deve ser adotado o bloqueio de versões vulneráveis por meio do gerenciamento de dependências da aplicação.
## 4.4 — Vulnerabilidade de Regular Expression Denial of Service (ReDoS)
---
O pacote **nth-check 1.0.2** apresentou a vulnerabilidade **CVE-2021-3803**, classificada como HIGH.
### 4.4.1 — Impacto
---
A falha permite ataques de negação de serviço através do envio de entradas especialmente construídas que provocam processamento excessivo de expressões regulares.

Um atacante pode consumir recursos da aplicação até provocar lentidão ou indisponibilidade do serviço.
### 4.4.2 — Correção
---
Atualização para a versão corrigida:

```json
{
  "nth-check": "^2.0.1"
}
```

A atualização elimina o algoritmo vulnerável responsável pelo comportamento exponencial.
## 4.5 — Containers Executando como Usuário Root
---
O Semgrep identificou que os Dockerfiles da API e do frontend executam os processos com privilégios de root.
Essa prática viola o princípio do menor privilégio e é considerada uma vulnerabilidade de configuração.
O resumo do Semgrep aponta explicitamente a ausência de usuários não privilegiados nos containers.
### 4.5.1 — Impacto
---
Caso uma vulnerabilidade de aplicação seja explorada, o atacante obtém privilégios equivalentes ao usuário root dentro do container.

Embora exista isolamento proporcionado pelo Docker, ataques de escape de container ou movimentação lateral tornam-se mais impactantes quando processos privilegiados são utilizados.
### 4.5.2 — Correção
---
Deve ser criada uma conta dedicada para execução da aplicação:

```dockerfile
RUN addgroup --system appgroup
RUN adduser --system appuser

USER appuser
```

A aplicação deve executar sem privilégios administrativos, reduzindo significativamente o impacto de um eventual comprometimento.
## 4.6 — Dependências Desatualizadas com Correções Disponíveis
---
O Trivy identificou um total de:
- 18 vulnerabilidades em dependências Python;    
- 85 vulnerabilidades em dependências JavaScript;    
- 4 vulnerabilidades de alta severidade no ambiente Python.    
### 4.6.1 — Impacto
---
Dependências desatualizadas representam um dos vetores mais comuns de comprometimento de aplicações modernas.
Muitas das falhas identificadas já possuem correções publicamente disponíveis, o que aumenta a probabilidade de exploração por atacantes.
### 4.6.2 — Correção
---
Deve ser realizado um processo de atualização controlada das bibliotecas vulneráveis:

```bash
pip install --upgrade -r requirements.txt
npm audit fix
npm update
```

Após a atualização, uma nova execução da pipeline deverá confirmar a redução do número de vulnerabilidades e a eliminação dos componentes classificados como High Severity.
## Resumo das Correções Recomendadas
---
As ações de remediação recomendadas concentraram-se em três frentes principais:
1. **Atualização de dependências vulneráveis** (Flask-CORS, React Router, Rollup, nth-check e demais bibliotecas com correções disponíveis).    
2. **Fortalecimento da infraestrutura de containers**, removendo execução como root.    
3. **Redução da superfície de ataque da aplicação web**, especialmente em componentes relacionados a CORS, redirecionamentos e processamento de requisições.    

Com essas correções, os riscos classificados como médios e altos identificados pela análise SCA e SAST serão significativamente reduzidos, aumentando a segurança geral da aplicação e da pipeline DevSecOps.