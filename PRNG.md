---
aliases:
  - Números Pseudo-Aleatórios
  - Pseudo-aleatoriedade
---
Em muitas situações em criptografia, é importante gerar números aleatórios:
- "geração" de [números primos](Number-Theory.md)
- geração de chaves criptográficas
- em esquemas de cifragem e de [assinatura digital](Digital-Signatures.md)

Geração de números aleatórios de forma não determinística é muito caro e difícil
- através de "cara-ou-coroa" ou outros métodos físicos

Na prática, usam-se geradores de números pseudo-aleatórios (PRNG)
- Função G que tem como entrada uma seed de tamanho $\lambda$ e como saída uma string binária de tamanho $\lambda + ℓ$
    - é determinística, portanto G(s) depende apenas da seed s
    - existem apenas $2^{\lambda}$ possibilidades de saída para G
- entretanto, a distribuição de saídas deve ser indistinguível da distribuição uniforme
    - Existem testes estatísticos que nos dizem se uma saída tem as propriedades esperadas de uma distribuição uniforme
# Geradores de Congruência Linear
---
Não é um gerador seguro para uso criptográfico
- $\large X_{n+1} = (a \cdot X_n + c) \mod m$.
    - módulo $m$, multiplicador $a$, incremento $c$ e semente inicial $X_0$ ($0 \leq X_n < m$)
- Dependente na boa escolha de parâmetros
    - $m$ deve ser grande para produzir uma longa série de números
        - próximo ou igual a $2^{31}$.
    - a normalmente é 16807
- Teste para avaliar a qualidade da função:
    - deve gerar todos os números entre 0 e m-1 antes de repetir
    - a sequência gerada deve parecer aleatória
    - a função deve ser eficiente
# CSPRNG
---
___Cryptographically Secure Pseudo-Random Number Generator___:
- Existem bons candidatos, mas nenhum 100% seguro for provado existir
    - Candidatos baseados em funções de hash e outras primitivas criptográfica; ou problemas difíceis
- Se existir, $P \neq NP$.
# Geradores Criptográficos
---
Fazem uso de cifras de bloco simétricas
- Não carregam padrões da entrada

O modos mais comuns usados são os __CTR__ e __OFB__.
- Usa como _seed_ uma chave $K$ e um valor $V$, atualizado a cada iteração
- Os bits aleatórios são produzidos em blocos
- o CTR soma 1 iterativamente ao valor além da encriptação e o OFB aplica a encriptação mais de uma vez.