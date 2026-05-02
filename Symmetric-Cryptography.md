---
aliases:
  - Criptografia Simétrica
---
```mermaid
---
config:
  look: classical
  theme: forest
  layout: dagre
---
stateDiagram
    A: Texto Claro
    B: Algoritmo de Cifragem
    C: Chave K
    D: Algoritmo de Decifragem
    E: Texto Claro
    A --> B
    C --> B
    C --> D: Canal Seguro
    B --> D: Y = E(X, K)
    D --> E: X = D(Y, K)
```
# Proteção contra Análise Estatística de Frequência
---
Para evitar que o texto cifrado contenha padrões estatísticos que permitam identificar o texto original ou a chave:
- __Difusão__:
    - Busca dissipar os efeitos da estrutura estatística do __texto original__ no cifrado
    - Aplicação sucessiva de __permutações__ para levar o efeito de cada bit do texto claro a vários bits do texto cifrado e equilibrar o diagrama de frequência.
- __Confusão__:
    - Busca dissipar os efeitos da estrutura estatística da __chave__ no texto cifrado
    - Aplicação de algoritmos __substitutivos__ complexos para tornar mais difícil deduzir a chave.

Criptoanálise:
- _Linear_:
    - Busca um sistema de equações lineares relacionando os bits da mensagem, cifra e chave em busca de padrões
- _Diferencial_:
    - Avalia os efeitos que alterações na entrada provocam na saída
    - Como o XOR de 2 entradas e saídas para identificar a chave usada
- `**` Ambos são probabilísticos, exigindo mais pares entrada-saída conforme a complexidade do algoritmos de criptografia.

# Cifras de Bloco
---
2 Tipos de criptografia simétrica:
1. __Cifras de Stream/Fluxo__:
    1. A chave passa por um algoritmo que gera uma chave aleatória para cada bloco
2. __Cifras de Bloco__:
    1. Chave é usada diretamente para encriptar e decriptar vários blocos

Cifras de bloco modernas são _iterativas_:
- Com uma sequência de _n_ <u>rodadas</u> e um _key schedule_ produzindo _n_ <u>subchaves</u> $k_i$ através da chave $k$:
- Cada rodada aplica uma função sobre $k_i$ e o estado da mensagem, gerando uma mensagem mais distante da original e mais próxima do texto cifrado
- A decifragem é feita com uma função inversa (que também depende da chave).
## DES
---
Data Encryption Standard: 1977
- Não é mais considerado seguro para o poder de computação atual.
- __Cifra de Bloco__.

Funcionamento:
1. A entrada é dividida em blocos de 64 bits
2. A chave de 56 bits é usada para gerar 16 sub-chaves $K_i$ de 48 bits cada
    1. O espaço de chave é muito pequeno, permitindo ataques de força bruta
3. A entrada sobre uma permutação inicial (IP)
    1. Gera $L_0R_0$
4. A entrada permutada e chaves passam por 16 rodadas de uma mesma função
    2. A mensagem iterada a cada rodada é dividia em lado direito ($R_{i-1}$) e esquerdo ($L_{i-1}$) e após a função torna-se o próximo estado ($R_i$ e $L_i$)
    3. O lado direito $R_{i-1}$ no início da rodada vira o lado esquerdo da próxima rodada
        1. $L_i = R_{i-1}$
    4. Ao mesmo tempo, o lado direito $R_{i-1}$ é enviado, junto à chave $K_i$ , para a função de _substituição/permutação_ __f__:
        1. Na função f, $R_{i-1}$ é permutado e expandido para 48 bits pela função __E__.
        2. O resultado de E e a chave passam por um _XOR_ para uma saída de 48 bits
        3. O resultado do _XOR_ vai para as _Caixas S/S-Box_, que fazem substituição e retornam só 32 bits
            1. Uma "tabela-verdade" que mapeia valores de bytes para outros
            2. Aumentam a resistência a ataques diferenciais
        4. A saída das caixas S sofre mais uma permutação antes de terminar
    5. o resultado da função f passa por XOR com o lado esquerdo da entrada para virar o lado esquerdo da próxima rodada
        1. $R_i = L_{i-1} \oplus f(R_{i-1}, K_i)$
5. O lado esquerdo (32 MSB) e direito (32 LSB) são trocados
    2. recebe $L_{16}R_{16}$ e envia $R_{16}L_{16}$
6. A permutação é revertida na entrada cifrada para gerar o bloco de saída (64 bits)
```mermaid
stateDiagram
    A: Entrada
    B: IP
    C: Chave
    D: Geração de Subchaves
    E: Round 1
    F: Round 1..16 
    G: Round 16
    H: Swap (32 Bits)
    I: 1/IP
    J: Saída
    A --> B: 64 Bits
    B --> E: Initial Permutation
    C --> D: 56 Bits
    D --> E: K1
    state fork_state <<fork>>
    state join_state <<join>>
    E --> fork_state
    join_state --> G
    D --> G: K16
    G --> H
    H --> I
    I --> J: 64 Bits
    state F {
        fork_state --> L: 32 Bits
        L: R(i-1)
        M: L(i)
        N: R(i)
        O: f
        P: (+)
        L --> R: 32 Bits
        L --> M
        M --> join_state
        N --> join_state
        state O {
            R: E
            S: (+)
            T: Caixas S
            U: P
            R --> S: 48 Bits
            S --> T: 48 Bits
            T --> U: 32 Bits
            U --> P
        }
        K: L(i-1)
        fork_state --> K: 32 Bits
        K --> P
        P --> N
    }
    D --> S: Ki (48 bits)
```

## AES
---
_Advanced Encryption Standard_:
- Desenvolvido para substituir o DES
- Também um cifrador de bloco
    - blocos de 128 bits
    - chaves de 128, 192 e 256 Bits
- O número de rounds varia com o tamanho da chave
    - 10, 12 e 14
    - As chaves são expandidas para 176, 208 e 240 bits
- É eficiente em software e hardware e nenhum ataque geral for significativamente mais rápido que a força bruta

Funcionamento:
1. A entrada é dividida em blocos de 128 bits
    1. 16 Bytes, matrizes 4x4
2. A chave é usada para criar $N+1$ sub-chaves de 128 bits
3. Aplica-se uma transformação inicial usando a chave $K_0$.
    1. Apenas `AddRoundKey` é aplicada
4. Aplicam-se mais $N$ rodadas
    1. Rodadas de 1 a $N-1$ aplicam 4 transformações 
        1. `SubBytes`
            1. Faz substituições bit-wise com uma caixa S
        2. `ShiftRow`
            1. A 1ª linha não é alterada
            2. A 2ª sofre um left-shift circular de 1 byte
            3. A 3ª sofre um left-shift circular de 2 bytes
            4. A 4ª sofre um left-shift circular de 3 bytes
        3. `MixColumns`
            1. Transformação Linear para substituir as colunas
            2. Ou seja, multiplicar por uma matriz pré-determinada
                1. A implementação prática é baseada em XOR's
        4. `AddRoundKey`
            1. Xor da saída anterior com a sub-chave, coluna a coluna ou byte a byte
    2. A rodada $N$ não aplica a transformação `MixColumns`
        1. Permite que a cifra seja decifrada
        2. 
```mermaid
stateDiagram
    A: Entrada
    B: AddRoundKey
    C: Chave
    D: Geração de Subchaves
    E: Round 0 < i < N
    C --> D: 128/192/256 Bits
    A --> B: 128 Bits
    D --> B: K0 (128 Bits)
    B --> K

    D --> N: Ki
    state E {
        K: SubBytes
        L: ShiftRows
        M: MixColumns
        N: AddRoundKey
        K --> L
        L --> M 
        M --> N
    }
    N --> O: 4 Transformações
    G: Round N
    H: Saída
    D --> Q: KN
    state G {
        O: SubBytes
        P: ShiftRows
        Q: AddRoundKey
        O --> P
        P --> Q
    }
    Q --> H: 3 Transformações
```

## Modos de Operação
---
Ao usar cifras de bloco em múltiplos blocos de texto claro, padrões podem ser percebidos de forma a prejudicar a segurança.
- Por isso, existem _modos de operação_ desenvolvidos para melhorar ou adaptar um cripto-algoritmo.
- 5 modos de operação são aplicáveis em qualquer cifra de bloco
- se preciso, o texto plano será concatenado com alguns bits extras (padding) para ter um comprimento múltiplo do tamanho dos blocos
    - Um exemplo de padding é 1 seguido dos 0's necessários para complementar o tamanho necessário

Propriedades para a avaliação de modos de operação superiores ou inferiores:
- __overhead__:
    - operações adicionais necessárias para cifragem e decifragem
- __recuperação de erros__:
    - um erro no i-ésimo bloco cifrado (Ci) afeta apenas quantos blocos decifrados
- __propagação de erros__:
    - um erro na transmissão do i-ésimo bloco cifrado (Ci) afeta o bloco decifrado Pi e todos os blocos subsequentes
- __difusão__:
    - como a estatística do texto em claro é refletida no texto cifrado, 
    - previsibilidade, falta de aleatoriedade
- __segurança__:
    - se os blocos de texto cifrados vazam informações sobre os textos em claro
### ___ECB___: Electronic Codebook
---
Cada bloco é codificado de forma independente usando a mesma chave
- Pode ser necessário fazer padding no último bloco para atingir _b_ bits
    - b = 56 para DES
    - b = 128 para AES
- _Codebook_ refere-se ao fato de que para uma dada chave, existe um único texto cifrado para cada bloco de texto claro
- __Problema__: repetição de blocos de entrada produzem a mesma saída
    - auxilia na criptoanálise
- Segurança só para transmissão de dados únicos/pequenos
    - menores que o tamanho de um bloco
### ___CBC___: Cipher Block Chaining
---
Realiza um _XOR_ de um bloco cifrado com o próximo ainda não cifrado
- $c_i = E(c_{i-1} \oplus p_i, k)$.
- O 1º bloco usa um número pseudoaleatório __IV__ para o XOR
    - IV: Vetor de Inicialização
        - gerado em cada cifragem
        - normalmente será enviado junto à mensagem
    - Não necessariamente secreto
        - Será necessário para a decifragem
    - Não deve ser reusado com a mesma chave
- Ou seja, apesar de sempre usar a _mesma chave_ na criptografia, 2 blocos de texto claro iguais produzirão 2 blocos cifrados diferentes
- Muito usado para autenticação de dados ([MAC](MAC.md)) e transmissões de propósito geral orientadas a bloco
- __Não é paralelizável__.
### ___CFB___: Cipher Feedback
---
Cifra novamente o bloco cifrado e só faz XOR com o próximo bloco de texto claro
- $c_i = E(c_{i-1}, k) \oplus p_i$.
    - O 1º bloco usa um número pseudoaleatório IV como $c_0$.
- Pode ser usado para converter uma cifra em bloco em cifra em stream
    - o texto claro é processado s bits por vez, s ≤ b
    - não há a necessidade de padding caso o texto plano tenha um número de bits múltiplo de s
- Pode usar o mesmo algoritmo para cifrar e decifrar
    - Já que basta gerar a chave que passará pelo XOR e se obtém o texto claro
- Opera em tempo real, usado para transmissão de dados e [autenticação](Auth-Protocols.md)
    - a transmissão normalmente em fluxo ao invés de blocos
- __Não é paralelizável__.
### ___OFB___: Output Feedback
---
A saída do cifrador (não o texto cifrado) é usada em outro cifrador para gerar uma nova _keystream_ que passará por XOR com o texto claro
- $o_i = E(o_{i-1}, k)$.
    - $o_0$ do 1º bloco é um _Nounce_, usado apenas 1 vez, por segurança
- $c_i = o_i \oplus p_i$.
- Ou seja, a saída do cifrador é retroalimentada para gerar um stream de bits
    - gerando uma _keystream_ independente do texto claro
- Se os blocos cifrados chegam foram de ordem:
    - precisa guardar a keystream inteira para decifragem
- Todos os blocos de texto claro tem tamanho de b bits
    - se o último tiver u < b bits, usa-se apenas os u bits mais significativos da saída $o_N$
- Usado em canais ruidosos
    - já que erros em um $c_i$ não se propagam na decifragem
- IV precisa ser um nounce por questões de segurança
- __Não é paralelizável__.
### ___CTR___: Counter Mode
---
O cifrador é alimentado com 1 chave e 1 contador (com valores diferentes em cada bloco) de forma que cada bloco passa por XOR com um valor diferente
- $c_i = E(ctr_{i}, k) \oplus p_i$.
    - se o último bloco tiver u < b bits, são usados apenas os u bits mais significativos
    - gera uma _stream_ de bits, ou seja, valores diferentes e não dedutíveis para cifrar cada bloco
    - o $ctr_0$ precisa ser um _Nounce_, já que todas as chaves podem ser encontradas a partir dele
- __Paralelizável__.
    - Lida com blocos fora de ordem
    - basta saber o número do bloco para calcular o _counter_ dele, não precisa guardar a _keystream_ toda
- Usado para links de alta velocidade e transmissão de dados em bloco