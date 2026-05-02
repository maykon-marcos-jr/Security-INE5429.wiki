---
aliases:
  - Funções de Hash
  - Hash

tags:
  - Math
---
Hash normalmente tem tamanho fixo e é inviável obter a entrada a partir da saída (__função de caminho único__) e qualquer alteração na mensagem original gera resultados radicalmente diferentes.

Uma função de hash recebe como entrada uma mensagem _M_ de tamanho variável e produz uma saída _H(M)_ de tamanho _fixo_.
- A saída h = H(m) também é chamada de hash

# Colisão de hash
---
Como a entrada tem tamanho arbitrário e a saída tem tamanho fixo, valores
diferentes de M resultam no mesmo hash h.
- Chamamos isso de ___colisão de hash___.
- E não há como garantir que a mensagem errada colidindo não fará sentido (existem casos onde aconteceu)
# Requisitos
---
Requisitos de segurança de uma função de hash criptográfica:
- Tamanho de entrada variável e de saída fixo
    - A entrada quase sempre tem um tamanho máximo,
        - ainda que o limite seja muito maior que a saída
        - No SHA-512, a entrada pode ter até $2^{128}$ _bits_ e a saída 512.
    - Normalmente usa padding para padronizar o tamanho da entrada também
- Fácil de computar para qualquer entrada
- **Resistência à pré-imagem**:
    - dado H(x), é inviável achar x
- **Resistência à 2ª pré-imagem**:
    - dados x e H(x), é inviável encontrar y ≠ x com H(x) = H(y)
- __Resistência à colisão__:
    - inviável achar dois valores x ≠ y com H(x) = H(y)
    - Similar a resistência à 1ª imagem, mas aqui pode-se escolher qualquer x além de qualquer y
- Saída passa nos testes de pseudo-aleatoriedade
    - Já que padrões poderiam permitir a inversão
# Segurança das funções de hash
---
Um ataque de força bruta depende apenas do tamanho da saída da função, e não do algoritmo.
- Para uma função H com saída de m bits, encontrar x dado h = H(x) exige esforço proporcional a $2^m$ tentativas
    - estatisticamente, encontra-se algum x que gera o hash após tentar metade das possibilidades, ou seja, $2^{m-1}$.
        - Naturalmente, não necessariamente o x encontrado será a mensagem, dificilmente será.
        - Esse ataque, embora não permita decifrar a mensagem, ainda permite violação de [Integridade](Data-Integrity.md).
    - primeira e segunda pré-imagens
- Para encontrar dois valores diferentes x e y tal que H(x) = H(y), precisamos de um esforço muito menor,
    - de apenas $2^{m/2}$ tentativas
    - graças ao paradoxo do aniversário.
        - Em um grupo aleatório de 23 pessoas, há 50% de chance de 2 delas fazerem aniversário no mesmo dia
        - $\sqrt{365} = 22.3$.
- Por isso é importante que uma saída hash seja grande também.

## SHA-512
---
Os passos do algoritmo adicionam redundância e interdependência
- Cada bit da saída depende de todos os bits da entrada
- Isso faz com que seja improvável que duas mensagens aleatórias mapeiem para o mesmo hash.
- Os outros algoritmos da família SHA-2 funcionam de maneira similar

```mermaid
stateDiagram
    S01: Mensagem (L bits)
    S02: | 10..0
    S03: | Tamanho da Mensagem

    S11: M1
    S12: M2
    S13: M...
    S1N: MN
    
    S21: F
    S22: F
    S23: F...
    S2N: F
    
    S30: H0 (IV)
    S31: H1
    S32: H2
    S33: H...
    S3N: HN
    
    S41: (+)
    S42: (+)
    S43: (+)...
    S4N: (+)
    
    S01 --> S11: 1024 bits
    S01 --> S12: 1024 bits
    S01 --> S13: ... bits
    S01 --> S1N: x bits
    S02 --> S1N: 1024 - (128 + x)  bits
    S03 --> S1N: 128 bits
    
    S11 --> S21: 1024 bits
    S12 --> S22: 1024 bits
    S13 --> S23: ... bits
    S1N --> S2N: 1024 bits
    
    S21 --> S41: 1024 bits
    S22 --> S42: 1024 bits
    S23 --> S43: ... bits
    S2N --> S4N: 1024 bits
    
    S41 --> S31: Hash (1024 bits)
    S42 --> S32: Hash (1024 bits)
    S43 --> S33: Hash (...  bits)
    S4N --> S3N: Hash (1024 bits)
    
    S30 --> S21: 512 bits
    S31 --> S22: 512 bits
    S32 --> S23: 512 bits
    S33 --> S2N: 512 bits
    
    S30 --> S41: 512 bits
    S31 --> S42: 512 bits
    S32 --> S43: 512 bits
    S33 --> S4N: 512 bits
    
```

Funcionamento
- Entrada: mensagem < que $2^{128}$ bits
    - Processada em blocos de 1024 bits cada
    - Padding 10…0 é adicionado para garantir comprimento específico
    - Bloco de 128 bits contém o tamanho (L) da mensagem original (antes do padding)
- Saída: resumo de 512 bits
- Inicialização do H0 com valores pré-determinados (Vetor de Inicialização)
- Processamento de cada bloco i utilizando o valor intermediário $H_{i-1}$.
    - Que, junto ao bloco da mensagem $M_i$ passa pela função F e por uma adição palavra a palavra (4 bytes) $\mod 2^{64}$.

```mermaid
stateDiagram
    Mi: M[i]
    H: H[i-1]
    Hi: H[i]
    MS: Message Schedule
    
    W0: W0
    Wt: Wt
    W79: W79
    
    K0: K0
    Kt: Kt
    K79: K79
    
    R0: Round 0
    Rt: Round t...
    R79: Round 79
    
    state pdiv <<fork>>
    
    P1: (+)
    P2: (+)
    P3: (+)
    P4: (+)
    P5: (+)
    P6: (+)
    P7: (+)
    P8: (+)
    
    Mi --> MS
    MS --> W0
    MS --> Wt
    MS --> W79
    W0 --> R0
    
    H --> R0: a
    H --> R0: b
    H --> R0: c
    H --> R0: d
    H --> R0: e
    H --> R0: f
    H --> R0: g
    H --> R0: h
    
    K0 --> R0
    Wt --> Rt
    
    R0 --> Rt: ... a
    R0 --> Rt: ... b
    R0 --> Rt: ... c
    R0 --> Rt: ... d
    R0 --> Rt: ... e
    R0 --> Rt: ... f
    R0 --> Rt: ... g
    R0 --> Rt: ... h
    
    W79 --> R79
    Kt --> Rt
    
    Rt --> R79: a ...
    Rt --> R79: b ...
    Rt --> R79: c ...
    Rt --> R79: d ...
    Rt --> R79: e ...
    Rt --> R79: f ...
    Rt --> R79: g ...
    Rt --> R79: h ...
    
    K79 --> R79
    
    R79 --> P1
    R79 --> P2
    R79 --> P3
    R79 --> P4
    R79 --> P5
    R79 --> P6
    R79 --> P7
    R79 --> P8
    
    
    pdiv --> P1
    pdiv --> P2
    pdiv --> P3
    pdiv --> P4
    pdiv --> P5
    pdiv --> P6
    pdiv --> P7
    pdiv --> P8
    H --> pdiv
    
```

A função F consistem em 80 rounds para cada bloco de texto a ser processado
- Entrada: bloco $M_i$ e valor intermediário $H_{i-1}$.
- Saída: valor intermediário $H_i$.
- Cada $W_t$ consiste em 64 bits derivados da $M_i$.
- Cada $K_t$ é uma constante pré-determinada
    - provê uma "aleatoriedade" à saída
- Cada _round_ calcula operações elementares
    - como somas, operações binárias (and, xor, not) e rotações