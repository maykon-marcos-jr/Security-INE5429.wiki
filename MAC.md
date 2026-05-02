---
aliases:
  - CMAC
  - Código de Autenticação de Mensagem
  - Códigos de Autenticação de Mensagem
  - Códigos de Autenticação de Mensagens
  - HMAC

tags:
  - Auth
---
Message Authentication Code
- Um MAC utiliza uma chave __K__ para gerar um pequeno bloco de tamanho fixo chamado __checksum__, __tag__ ou __MAC__
    - que é anexado à mensagem e enviado ao destinatário
- Assume-se que ambas as partes comunicantes compartilham uma chave secreta __K__
    - que apenas os dois conhecem
- Se o __MAC__ recebido é igual ao __MAC__ calculado pelo destinatário, ele sabe que:
    - a mensagem não foi modificada (integridade)
    - a mensagem veio da fonte esperada (autenticidade)
- __MAC__ é uma função de muitos-pra-um,
    - ou seja, para uma chave __K__, muitas mensagens diferentes produzem o mesmo __MAC__
    - questões de colisão também são observadas aqui
- Se um atacante não conhece __K__, ele não pode modificar __M__ e __MAC__ sem ser percebido

```mermaid
stateDiagram
    M1: Mensagem M (Lado 1)
    M2: Mensagem M (Lado 2)
    
    A1: Algoritmo MAC
    A2: Algoritmo MAC
    
    K1: K
    K2: K
    
    Mac1: MAC (Lado 1)
    Mac2: MAC (Lado 2)
    
    M3: Mensagem M
    M3: MAC
    
    K2 --> A2
    M1 --> M3
    M1 --> A1
    K1 --> A1
    A1 --> Mac1
    Mac1 --> M3
    
    M2 --> A2
    M2 --> M3
    A2 --> Mac2
    M3 --> Mac2: ?
```

[Criptografia simétrica](Symmetric-Cryptography.md) garante um certo nível de integridade e autenticidade
- apenas quem possui a chave secreta pode cifrar e decifrar
- se a mensagem for alterada durante a transmissão, a decifragem resultará em dados sem sentido

Entretanto, MAC's são mais interessantes quando:
- a confidencialidade não é um requisito importante.
    - por exemplo, verificação de autenticidade de programas de computador
- existe uma alta demanda e necessidade de eficiência
    - não é possível decifrar todas as mensagens recebidas, a [autenticação](Auth-Protocols.md) é feita de maneira seletiva
- a mensagem é enviada para vários destinatários (broadcast)
    - mensagens são enviadas em claro para todos, mas apenas um destinatário possui a chave secreta e verifica a integridade/autenticidade
    - se ocorrer um problema, os outros destinatários são notificados por um alarme geral

Requisitos e segurança
- Assume que o atacante conheça a mensagem ___M___ e o ___MAC___ produzido, mas não conheça ___K___
- O algoritmo ___MAC___ deve satisfazer os seguintes requisitos:
    - o atacante não deve ser capaz de criar uma outra mensagem ___M'___ que tenha o mesmo ___MAC___ da mensagem conhecida ___M___.
    - o algoritmo deve ser uniformemente distribuído
        - um ataque de força bruta deve ser inviável
    - deve ser muito difícil para um atacante modificar ___M___ de maneira a produzir uma mensagem modificada ___M'___ que tenha o mesmo ___MAC___ da primeira.
- Medimos a segurança de um algoritmo ___MAC___ comparando o esforço para quebrá-lo com o esforço requerido para um ataque de força bruta
    - um algoritmo ideal requer um esforço igual ou superior
# HMAC
---
Keyed-Hash Message Authentication Code
- Funções de hash não possuem chaves e portanto não podem ser utilizadas diretamente na construção de MAC's
- O HMAC, portanto, busca incorporar uma chave secreta em uma função [Hash](Hash.md).
    - Usa funções de hash disponíveis sem modificá-las
        - permite fácil substituição da função de hash,
        - caso uma mais rápida ou mais segura seja criada
- preserva a rápida performance das funções de hash
    - usa e manipula chaves de maneira simplificada
- análise criptográfica bem compreendida
    - baseada na função de hash
- A probabilidade de sucesso de um ataque no HMAC é equivalente à probabilidade de se encontrar colisões na função de hash utilizada

$$
HMAC(K, M) = H[\quad  (K^+ \oplus opad) || H[ (k^+ \oplus ipad) || M ] \quad ]
$$
```mermaid
stateDiagram
    K1: K+
    
    iP: ipad
    
    p1: (+)
    
    b1: ||
    Y0: M[0] (b bits)
    Y1: M[1] (b bits)
    YL: M[L-1] (b bits)
    
    IV1: IV
    H1: HASH
    
    Ht: H(Si || M)
    
    K2: K+
    oP: opad
    p2: (+)

    b2: ||
    So: So
    pad: ...
    
    IV2: IV
    H2: HASH
    
    K1 --> p1
    iP --> p1
    p1 --> Si
    
    state b1 {
        Si
        Y0
        Y1
        YL
    }
    
    b1 --> H1
    IV1 --> H1: n bits
    H1 --> Ht: n bits
    Ht --> pad: Pad to b bits
    
    K2 --> p2
    oP --> p2
    p2 --> So: b bits
    
    state b2 {
        So
        pad
    }
    
    b2 --> H2
    IV2 --> H2: n bits
    H2 --> [*]: n bits
```
- Mensagem é dividida em __L__ blocos $M[i]$ de _b_ bits cada
- A chave $K^+$ (___K___ com padding de 0 à esquerda para completar _b_ bits)
- _opad_ e _ipad_ fazem um _flip_ dos bits de __K__
    - __ipad__: 00110110 = 0x36 (repetido $\dfrac{b}{8}$ vezes)
    - __opad__: 01011100 = 0x5C (repetido $\dfrac{b}{8}$ vezes)
- $S_i \text{ e } S_o$ podem ser pré-computados
# CMAC
---
Cipher-Based Message Authentication Code
- Mensagem é dividida em ___n___ blocos de tamanho ___b___
- Cada bloco é cifrado utilizando um algoritmo simétrico e uma chave ___K___
    - ___b___ depende do algoritmo escolhido
    - A cifra simétrica indicada é _AES_ (b = 126)
- Uma sub-chave ___K1___ é utilizada no último bloco
- A saída consiste nos bits mais mais significativos
    - mais à esquerda
- Aplicações com hardware dedicado para cifras podem oferecer um desempenho superior ao ___CMAC___
    - Mas funções de hash geralmente são mais eficientes em software do que cifras simétricas
- HMAC oferece maior flexibilidade e implementação mais simples, já que pode ser utilizado com diversas funções de hash que são amplamente disponíveis nas bibliotecas

```mermaid
stateDiagram
    E1: Encrypt
    E2: Encrypt
    Et: ...Encrypt...
    EN: Encrypt
    o2: (+)
    ot: ...(+)...
    oN: (+)
    msb: MSB(Tlen)
    
    K1: K
    K2: K
    Kt: K
    KN: K
    KN1: K1
    
    state M {
        M1: M[1]
        M2: M[2]
        Mt: ...
        MN: M[n]
    }
    
    K1 --> E1
    K2 --> E2
    Kt --> Et
    KN --> EN
    
    M1 --> E1: /b
    
    M2 --> o2
    E1 --> o2
    o2 --> E2
    
    Mt --> ot: Mt
    E2 --> ot
    ot --> Et
    
    Et --> oN
    MN --> oN
    KN1 --> oN
    oN --> EN
    
    EN --> msb
    msb --> [*]: T
```

