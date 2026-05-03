---
aliases:
  - Algoritmo de Euclides
  - Aritmética Modular
  - Logaritmo Discreto
  - Números Primos
  - Teorema de Euler
  - Teoria dos Números

tags:
  - Math
---
MDC
- O cálculo do mdc é importante para diversos algoritmos criptográficos
    - Se a e b são “relativamente primos”, isso significa que mdc(a,b) = 1
- A técnica de fatoração para encontrar o mdc só funciona para números compostos, cuja fatoração contém primos conhecidos/pequenos.

Fatoração
- Fatorar um número consiste em representá-lo como uma multiplicação dos primos que o compõem
- Fatorar um número em 2 ou mais primos é uma forma de provar que ele não é primo (composto)
- Para valores pequenos, é eficaz usar técnicas trivais
    - Tentar dividir sucessivamente por qualquer primo menor que $\sqrt{n}$.
- Existem algoritmos mais sofisticados, mas nenhum não-quântico é realmente eficiente para números grandes o suficiente.
    - Por isso é o problema usado no RSA
    - O algoritmo quântico usado é o _Shor_.
# Aritmética Modular
---
Módulo:
- Resto de uma divisão inteira
- Para quaisquer inteiros _a_ e _b_:
    - $a = b \cdot q + r$.
    - onde _q_ e _r_ também são inteiros, _q_ o quociente e _r_ o resto.
- $a \mod b = r \iff a = b \cdot q + r \iff q = \lfloor \dfrac{a}{b} \rfloor$.
    - Se r = 0, a é _divisível_ por b

Congruência:
- $a \equiv b \mod n \iff (a \mod n) = (b \mod n)$.
    - $a = n \cdot q_1 + r \land b = n \cdot q_2 + r$.
- $\mathbb{Z}_n$ é o conjunto de inteiros entre 0 e n-1, ou os inteiros módulo n

Aritmética Modular:
- Operações restritas em um espaço $\mathbb{Z}_n$:
    - $[(a \mod n) + (b \mod n)] \mod n = (a + b) \mod n$.
    - $[(a \mod n) - (b \mod n)] \mod n = (a - b) \mod n$.
    - $[(a \mod n) \cdot (b \mod n)] \mod n = (a \cdot b) \mod n$.
- Permitem acelerar cálculos, especialmente de **exponenciação**
    - $\begin{align}& 11^7 \mod 13 \\ & = 11 \times 11^4 \times 11^2 \mod 13 \\ & = 11 \times (11^2)^2 \times 121 \mod 13 \\ & = 11 \times 121^2 \times 4 \mod 13 \\ & = 11 \times 4^2 \times 4 \mod 13 \\ & = 11 \times 3 \times 4 \mod 13 \\ & = 132 \mod 13 \\ & = 2 \mod 13 \end{align}$.
- __Inversa Aditiva__ de a em $\mathbb{Z}_n$:
    - um inteiro _x_ tal que:
    - $a+x \equiv 0 \mod n$.
    - chamado também de $-a$.
- __Inversa Multiplicativa__ de a em $\mathbb{Z}_n$:
    - um inteiro _x_ tal que:
    - $a \cdot x \equiv 1 \mod n$.
    - chamado também de $\dfrac{1}{a}$ ou $a^{-1}$.
    - Nem todo número possui inversa multiplicativa
        - _a_ só é inversível em $\mathbb{Z}_n \iff mdc(a, n) = 1$.
- __Grupo Multiplicativo__:
    - $\mathbb{Z}_n^* = \set{a \in \mathbb{Z}_n \land mdc(a, n) = 1}$.
    - Ou seja, um inteiro entre 1 e $n$ que seja relativamente primo de $n$.
        - por consequência, qualquer membro de $\mathbb{Z}_n^*$ terá uma inversa multiplicativa
    - Se $n$ for primo. só 0 não possuirá inversa multiplicativa nem fará parte de $\mathbb{Z}_n^*$.
    - O número de elementos em $\mathbb{Z}_n^*$ é $\phi(n)$, o totiente de Euler ($|\mathbb{Z}_n^*| = \phi(n$).
        - Se $n$ for primo, $\phi(n) = n-1$.
        - Se $n = p \cdot q$, onde p e q são 2 primos, então: $\phi(n) = \phi(p)\phi(q) = (p-1)(q-1)$.
## Algoritmo de Euclides
---
$mdc(a, b) = mdc(b, a \mod b)$:
- Calculo do $mdc$ de números grandes
- Exemplo: $mdc(360, 84) = mdc(84, 24) = mdc(24, 12) = mdc(12, 0) = 12$.

```mermaid
stateDiagram
    state if_state1 <<choice>>
    S1: a <=> b
    S2: a mod b = r
    state if_state2 <<choice>>
    S3: a <= b
    S4: b <= r
    S5: MDC = B
    [*] --> if_state1
    if_state1 --> S1: a <= b
    if_state1 --> S2: a > b
    S1 --> S2
    S2 --> if_state2
    if_state2 --> S5: r == 0
    S5 --> [*]
    if_state2 --> S3: r > 0
    S3 --> S4
    S4 --> S2
```

## Algoritmo de Euclides Estendido
---
Lema/identidade de _Bézout_: O $mdc$ de 2 números sempre pode ser representado como uma combinação linear deles
- Sendo $mdc(a, n) = 1$, exite $a^{-1}$ em $\mathbb[Z]_n$
    - $mdc(a, n) = ax + ny$.
- Permite encontrar a inversa multiplicativa se $mdc(a, n) = 1$.
    - basta encontrar o x na equação
    - Funciona passando pelas etapas do algoritmo de Euclides e rastreando os quocientes usados para obter o resto da divisão
- Mais difícil de representar em diagrama
```python
def gcd_extended(a, b):
    x0 = 1
    y0 = 0
    x1 = 0
    y1 = 1

    while b > 0:
        q = a // b
        r = a % b

        a = b
        b = r

        tmp = x1
        x1 = x0  - (q * x1)
        x0 = x1

        tmp = y1
        y1 = y0  - (q * y1)
        y0 = y1

    # mdc, x, y
    return a, x0, y0
```
# Testes de Primalidade
---
## Teorema de Fermat
---
(Pequeno) Se p é primo e a é um inteiro positivo então $a^{p-1} \equiv 1 (\mod p)$.
- Ou $a^{p} \equiv a (\mod p)$.
- Requer $mdc(a, p) = 1$.
- Funciona como uma prova de __não__-primalidade, se $a^{p-1}$ não for congruente a 1 (mod $n$)
    - Normalmente usando $2^{n-1} \equiv 1 (\mod n)$. para verificar se $n$ é primo.
    - A contrapositiva não é sempre verdade, existem números não primos que também satisfazem a equação.
        - $2^{560} \equiv 1 (\mod 561)$, mas $561 = 3 \times 11 \times 17$.
    - Mas é usado mesmo assim para uma verificação rápida
## Teorema de Euler
---
$\huge mdc(a, n) = 1 \implies a^{\phi(n)} \equiv 1 (\mod n)$.
- Ou $\large a^{\phi(n)+1} \equiv a (\mod n)$.
- $n$ __não__ precisa ser primo

Usado na cifragem e decifragem do [[RSA]].
## Algoritmo de Miller-Rabin
---
Baseia-se no Teorema de Fermat, verificando-o várias vezes para aumentar a confiança
- Esse é um teste probabilístico:
    - Eficiente
    - Nunca responde “composto” se for primo
    - Mas pode responder “primo” e ser composto
- A principal ideia é que, dado um número ímpar n ele pode ser representado como:
  - $n-1 = 2^k \cdot m$
  - onde m é um número ímpar e k é o número de vezes que 2 divide n-1.
- Executa-se o próprio Miller-Rabin várias vezes, com várias bases ("a") diferentes, para aumentar a segurança
    - Se n for composto, a maioria das bases entre 1 e $n-1$ falhariam.

```python
def miller_rabin(a: int, n: int):
    m = n - 1
    k = 0
    while m % 2 == 0:
        m = m >> 1
        k += 1

    x = (a**m) % n
    if (x == 1) or (x == n-1):
        return "Provavelmente Primo"
    if ((a**m) % n) == 1:
        return "Provavelmente Primo"
    for i in range(0, k):
        x = m*(2**i)
        if (a**x) % n == n-1:
            return "Provavelmente Primo"
    return "Composto"
```
# Logaritmo Discreto
---
Sejam ___a___ e ___n___ inteiros relativamente primos, então existe pelo menos um inteiro ___m___ que satisfaça $a^m \equiv 1 (\mod n)$
- o menor inteiro positivo que satisfaça essa equação é chamado de ordem de a (mod n)
- se a tem ordem ϕ(n), dizemos que a é uma ___raiz primitiva___ módulo n.
    - $\large a^{\phi(n)} \equiv 1 (\mod n)$.

Seja a uma raiz primitiva e n um número primo, sabemos que $\phi(n) = n-1$.
- temos que $\large a^{\phi(n)} = a^{n-1} ≡ 1 (\mod n)$.
- Ao calcular $a^x (\mod n)$ para todo valor $1 \leq x \leq n-1$, produziremos todos os valores de $\mathbb{ℤ}_n^*$.
    - ou seja, podemos gerar todo o grupo multiplicativo $\mathbb{ℤ}_n^*$ a partir de uma raiz primitiva.
- Permite um gerador de [Números Pseudo-Aleatórios](PRNG.md) que gere um intervalo todo antes de repetir-se

__Logaritmo Discreto__:
- Para qualquer inteiro __b__ (menor que _p_) e _raiz primitiva_ __a__ de um número primo __n__, pode-se encontrar um único expoente __x__ tal que $b = a^x \mod n$.
    - esse expoente é o logaritmo discreto do número b para a base a (_mod n_)
- representa-se esse valor como $\large dlog_{a,n}(b)$.

Problema do logaritmo discreto
- ● Seja a equação: $\large b = a^x \mod p$.
    - dado __a__, __x__ e __p__, é fácil e eficiente calcular __b__, basta fazer exponenciação
- ● __Mas__: dado __b__, __a__ e __p__, geralmente é muito difícil encontrar __x__.
    - Acredita-se que a dificuldade é da mesma ordem de magnitude da dificuldade de fatorar os números requeridos para o RSA
- __Força bruta__: elevar a base ___a___ à diversas potências __x__ até achar o valor __b__
    - Como $1 \leq x \leq p-1$, se __p__ for grande o suficiente, força bruta é computacionalmente inviável