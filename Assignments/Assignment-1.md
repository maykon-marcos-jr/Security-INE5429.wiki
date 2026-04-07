---
tags:
  - Trabalho
---
# Análise de Segurança de um Sistema Real de Alta Relevância
---
O objetivo deste trabalho é desenvolver a capacidade de análise de segurança em nível mais próximo da prática profissional.
- Você deverá produzir um relatório técnico
- analisando a segurança de um sistema que você utiliza no seu dia a dia,
- mas com grau de complexidade elevado e impacto real.

A escolha do sistema é parte central da avaliação.
- Espera-se que você escolha um sistema que envolva:
- identidade digital, movimentação de valor, dados sensíveis ou decisões com impacto jurídico ou financeiro.
## Exemplos adequados incluem:
---
- **_Aplicativos bancários completos_**:
    - (Nubank, Inter, Banco do Brasil, etc.),
    - considerando autenticação, transações, recuperação de conta e fraude.
- **_Ecossistemas de identidade digital_**
    - (conta Google, Apple ID, Microsoft),
    - considerando centralização de acesso, recuperação de conta e federated login.
- **_Plataformas de mensagens com uso intensivo_**
    - (WhatsApp, Telegram),
    - considerando takeover de conta, engenharia social, backups e múltiplos dispositivos.
- **_Serviços de assinatura eletrônica_**
    - (gov.br, DocuSign),
    - considerando validade jurídica, autenticação e risco de uso indevido.
- **_Carteiras digitais e identidade_**
    - (gov.br, CNH digital, identidade digital),
    - considerando prova de identidade, uso indevido e impacto legal.
- **_Ambientes institucionais_**
    - (Moodle, sistemas acadêmicos, portais internos),
    - considerando autenticação, autorização e integridade de dados.
- **_Plataformas de nuvem pessoal_**
    - (Google Drive, iCloud),
    - considerando controle de acesso, compartilhamento e vazamento de dados.
- **_Plataformas de e-commerce com histórico de uso_**
    - (Amazon, Mercado Livre),
    - considerando pagamentos, fraude e reputação.
---
Não são aceitos sistemas genéricos, fictícios ou de baixa complexidade.
- **A escolha de um sistema simples implica limitação da nota máxima em 60%**.
## O relatório deve apresentar uma análise estruturada e aprofundada dos seguintes aspectos:

**Ativos**  
Identifique e discuta os ativos relevantes do sistema.
- Não basta listar elementos como “dados” ou “informações”.

É necessário identificar quais ativos são críticos como
- credenciais, tokens de sessão,
- dados financeiros, identidade digital,
- histórico de transações ou evidências com valor jurídico.

Discuta:
- quem depende desses ativos,
- qual o impacto de sua perda ou comprometimento
- e como eles circulam dentro do sistema.

**Adversários**  
Identifique adversários plausíveis para o sistema analisado.

Isso inclui
- usuários maliciosos, fraudadores,
- insiders, atacantes automatizados
- e, dependendo do sistema, até atores organizados.

Discuta motivações, capacidades técnicas e limitações.

A análise deve ser coerente com o tipo de sistema escolhido.

Não é esperado que todos os sistemas tenham adversários sofisticados,
- mas é esperado que os adversários descritos sejam realistas.

**Gerenciamento de risco**  

Analise os principais riscos do sistema.

Estruture a análise considerando cenários concretos, como:
- sequestro de conta,
- fraude financeira,
- acesso indevido,
- vazamento de dados,
- manipulação de informação ...

Para cada risco relevante,
- discuta probabilidade e impacto,
- e estabeleça uma priorização clara.
- Se tudo tiver alta prioridade é como se nada tivesse

Evite listas genéricas, devem ser adequadas ao domínio

O foco deve ser na capacidade de identificar o que realmente importa
- dentro do sistema analisado.

**Contramedidas**  
Descreva e avalie as contra-medidas existentes.

Isso inclui mecanismos como
- autenticação multifator,
- biometria,
- criptografia,
- controle de sessão,
- monitoramento de comportamento,
- mecanismos de recuperação de conta,
- políticas de segurança ...

A análise deve ir além da descrição e discutir a efetividade dessas medidas,
- possíveis falhas e cenários onde elas podem ser contornadas.

**Custo versus benefício**  
Discuta o equilíbrio entre segurança e custo dentro do sistema.

Avalie se as medidas existentes são proporcionais ao risco
- e se melhorias seriam justificáveis.

Considere impacto em
- usabilidade,
- custo operacional,
- complexidade
- e escalabilidade.

A análise deve demonstrar entendimento de que segurança envolve decisões e trade offs, 
- e não apenas a aplicação de controles.
## Avaliação
---
Cada um dos itens acima corresponde a 20% da nota final.

Para cada item, é esperado um nível de profundidade médio a alto,
- com no mínimo três parágrafos bem desenvolvidos.

A análise deve estar fundamentada nos conceitos discutidos em aula
- e apresentar coerência técnica.

O trabalho deve refletir o uso real do sistema escolhido.

Relatórios genéricos serão penalizados.
-  Bem como os que poderiam ser aplicados a qualquer sistema

A entrega deve ser feita obrigatoriamente em formato PDF.
- O sistema não permitirá envio em outro formato.

Trabalhos entregues com atraso sofrerão penalização de 50% da nota,
- independentemente do tempo de atraso.