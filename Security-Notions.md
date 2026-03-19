---
aliases:
  - Noções de Segurança

tags:
  - Philosophy
---
**Safety x Security**
- Ambos traduzem para _segurança_, mas apenas o 2º está ligado à Segurança da Computação
- _Safety_ seria sobre prevenção de falhas
- _Security_ presume um atacante
---
Segurança em Computação estuda como os sistemas computacionais se comportam na presença de um adversário com intenção de violar .
- Esse adversário tenta achar formas de comportamento não esperado que levam o sistema a falhar ou transparecer informações que não deveriam transparecer
- Essas falhas podem ser exploradas subvertendo a segurança.
---
**Hierarquia de Segurança**:
- **Level 0 - Assalto**:
    - Tentativas maliciosas de causar dano
- **Level 1 - Vulnerabilidade**:
    - Erros específicos que poderiam ser usados em um _Assalto_.
- **Level 2 - Fraqueza**:
    - Fatores que tornam sistemas predispostos a _Vulnerabilidade_.
---
Proteger um sistema exige conhecer o adversário:
- Quais os motivos para sermos atacados?
- Quais são as capacidades do atacante?
- O que ele sabe de antemão?
- Quais os pontos fracos da minha estrutura?
- Quais pressupostos da minha estruturas podem ser violados por ele?
- Quem pode ser o atacante?
- Qual o nível de acesso dele?
- Que contra-medidas eu posso tomar?
- O que eu faço pra continuar caso ele consiga entrar?
- Como eu descubro exatamente o que aconteceu?w
# Avaliação de Risco
---
O que uma invasão vai custar?
- Custo direto:
    - Dinheiro
    - Propriedade
    - Proteção
- Custo Indireto:
    - Reputação
    - Negócios futuros
    - Bem Estar
Qual a probabilidade destes custos?
- Qual a probabilidade de um ataque?
- Qual a probabilidade de sucesso?
# Custo das Medidas de Segurança
---
Nada que vai te deixar mais seguro é de graça
- Custos Diretos:
    - Projeto
    - Implementação
    - Execução
    - Falsos Positivos
- Custos Indiretos:
    - Perda de produtividade
    - Adição de complexidade
Um grande desafio é balancear custo versus risco:
- A Natureza humana torna difícil avaliar eventos de alto custo e baixa probabilidade, como andar de avião.

Contramedidas técnicas
- Software
- Hardware
Contramedidas não técnicas
- Legais
- Procedimentos
- Treinamento
- Auditoria
- Incentivos

# Onde Focar a Segurança
---
Componentes seguros
- Partes do sistema que tem que funcionar corretamente para que o sistema seja seguro
- Ex.: Hardware de proteção de chaves, TPM, etc
Superfície de ataque
- Que partes do sistema ficam expostos ao atacante?
- Ele consegue acesso direto a componente seguros?
Complexidade versus Segurança
- Ser seguro normalmente é sinônimo de ser simples.
- Muitas camadas abrem espaço para erros conceituais.