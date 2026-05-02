---
aliases:
  - Assinatura
  - Assinatura Digital
  - Assinaturas Digitais

tags:
  - Auth
  - Publick-Key
---
[MAC](MAC.md) protege emissor e destinatário de terceiros, mas não um do outro, já que ambos conhecem a chave usada
- É possível forjar uma mensagem, negar a autoria e atribuí-la ao outro indevidamente (já que se não foi 1 só pode ser o outro).
    - Permitiria fraudar documentos digitais.
- Para isso, além da chave comum, deve ser incluído uma _assinatura_ do criador que apenas ele poderia ter.
- Garante ___integridade___, ___autenticidade___ e ___não-repúdio___.

Um esquema de assinatura possui os seguintes ingredientes:
- mensagem m a ser assinada
- par de chaves (uma pública (pk) e outra privada (sk) )
    - E o algoritmo de geração de chaves Keygen
- algoritmo de assinatura
    - s = Sign(m, sk)
- algoritmo de verificação de assinatura
    - {0, 1} = Verify(m, s, pk)
    - 1: Válida; 0: Inválida
- extra: uma função de hash
    - Otimiza o tempo exigido para assinatura e verificação
        - Precisa ser resistente a 2ª pré-imagem
    - Assina e verifica só o hash da mensagem:
        - s = Sign(h(m), sk)
        - Verify(h(m), s, pk)

Requisitos
- A assinatura deve depender de cada bit da mensagem
    - Porque qualquer alteração na mensagem deve identificá-la como inválida
- Deve usar algo único do assinante
    - para prevenir falsificação e negação de assinatura por parte do assinante
- Deve ser fácil de produzir, reconhecer e verificar
    - Isto é, não proibitivo em termos computacionais.
- Deve ser computacionalmente inviável falsificar uma assinatura
    - tanto construir uma nova mensagem para uma assinatura existente
    - quanto construir uma assinatura falsificada para uma dada mensagem
    - Se um atacante conseguir calcular um par (___m___, ___s___) válido para uma mensagem ___m___ que não foi previamente assinada por Bob, dizemos que isso é uma __falsificação__.
    - Uma assinatura falsificada é uma assinatura válida produzida por alguém que não é dono da chave privada correspondente.
- Dever ser possível reter uma cópia da assinatura de maneira prática
    - Ou seja, ela não pode exigir memória demais

Um esquema de assinatura não pode ser incondicionalmente seguro
- já que o atacante pode testar todas as possíveis assinaturas s para dada mensagem m
    - ou seja, executar Verify(h(m), s, pk) para todo possível s
- O objetivo é o de encontrar esquemas de assinatura que sejam computacionalmente seguros

Modelos de ataques em assinaturas digitais
- ___key-only attack___:
    - o atacante conhece apenas a chave pública
- ___known message attack___:
    - o atacante conhece uma lista de mensagens e assinaturas previamente assinadas por Bob (m1, s1), (m2, s2), …
- ___chosen message attack___:
    - o atacante escolhe uma lista de mensagens m1, m2, .. e consegue a assinatura do Bob nessas mensagens
- ___selective forgery___:
    - com probabilidade não-negligenciável, o atacante consegue produzir uma assinatura válida para uma mensagem m escolhida por alguém e não previamente assinada por Bob
- ___existential forgery___:
    - o atacante é capaz de criar uma assinatura válida para pelo menos uma mensagem, ou seja, criar um par (m, s) para uma m não previamente assinada por Bob.
- ___total break___:
    - o atacante é capaz de determinar a chave secreta do Bob

## Usando [RSA](Asymmetric-Cryptography.md#RSA)
---
chave privada é utilizada na geração da assinatura (cifragem) e a chave pública na verificação (decifragem)
- $\large s = h^{sk} \mod n \iff h = s^{pk} \mod n$.
    - s é a assinatura digital e h o hash da mensagem.
    - sk (secreta) e pk (pública) são inversas multiplicativas em módulo $\phi(n)$.
    - o módulo $n$ precisa ser pelo menos 2048 bits e o hash deve ser resistente a colisões (muito importante para tornar o RSA mais seguro).
    - Simplesmente troca com qual chave se faz a 1ª exponenciação modular
- A assinatura é válida se o hash bate (ele é enviado junto)
    - $\large h(m) \equiv s^e (\mod n)$.
## ECDSA
---
Elliptic Curve Digital Signature Algorithm
1. Todos os participantes do esquema precisam utilizar os mesmos parâmetros globais
    1. que definem a curva a ser utilizada.
    2. como o primo __p__ para definir a curva $E_p(a, b)$,
    3. e o ponto $G = (x_g, y_g) \text{ em } E_p(a,b)$.
    4. a ordem do ponto G é um inteiro grande __n__.
2. O assinante deve gerar um par de chaves.
    1. A chave privada é um número aleatório,
        1. um inteiro aleatório __d__ entre 0 e __n__.
    2. enquanto a chave pública é um ponto da curva.
        2. $P = d \cdot G$, onde P será um ponto em 
3. O _hash_ da mensagem é assinado usando a chave privada e os parâmetros públicos.
    1. Exige gerar um outro inteiro aleatório ___k___ entre 0 e n
        1. $P_2 = kG = (x, y)$.
        2. Não é necessário na verificação
    2. A assinatura consiste em dois inteiros __r__ e __s__.
        1. $r = x \mod n$.
            1. Se _r_ = 0, gera outro _k_.
        2. $s = [k^{-1} (H(m) + d \cdot r)] \mod n$.
            1. Se _s_ = 0, gera outro _k_.]
    3. Retorna a assinatura.
4. Para verificar a assinatura, o verificador utiliza a _chave pública_, os _parâmetros globais_ e o valor __s__.
    - Gera um valor __v__ que é então comparado com __r__:
    1. Verifica que r e s são inteiros entre 1 e n-1
    2. $w = s^{-1}  \mod n$.
    3. $u1 = H(m) w  \mod n$.
    4. $u2 = r w  \mod n$.
    5. $X = (x_1, x_2) = u_1 \cdot G + u_2 \cdot Q$.
        1. se X = O, rejeite a assinatura
    6. $v = x_1 \mod n$.
    7. se v = r
        1. retorne "válida"
    8. senão:
        1. retorne "inválida"
5. Um novo valor k precisa ser gerado a cada nova assinatura, que precisa ser mantido em segredo
6. Os valores de k e k-1 podem ser calculados previamente, desde que mantidos em local seguro assim como a chave privada
# Padrões de Assinatura
---

## PKCS #7 
---
Descreve uma sintaxe padrão para armazenamento de dados cifrados ou assinados
- Arquivos no padrão PKCS #7 podem ser armazenados como PEM ou DER
- é possível converter `PEM <-> DER` e para outros formatos

___PEM___: codificação em base64 para certificados X.509 e chaves
- Arquivo de texto que codifica dados binários usando `base64`
- começa com `-----BEGIN` e termina com `-----END`
- arquivos geralmente possuem extensões `.crt, .pem, .cer, .key`

___DER___: codificação binária para certificados X.509 e chaves
- arquivos geralmente possuem extensões .der e .cer
## CMS
---
Cryptographic Message Syntax
- Sintaxe de encapsulamento de dados derivada do PKCS #7
- Genérica o suficiente para suportar diversos tipos de conteúdo
    - ex: dados, dados assinados, hash, dados cifrados, dados autenticados
- Contém diversas informações, além da assinatura:
    - como informações sobre os algoritmos utilizados, data, certificados envolvidos, lcrs, etc.
- Quando utilizado para representar conteúdo digital assinado, existem duas possibilidades de representação:
    - _attached_: estrutura assinada com conteúdo digital anexado no CMS
    - _detached_: estrutura assinada com conteúdo digital não incluído na estrutura CMS
## XMLDsig
---
XMLSignature
- Define uma sintaxe XML para assinaturas digitais
- contempla assinatura de diversos tipos de conteúdo
    - como dados codificados em ASCII, dados em código binário ou ainda dados formatados em XML
- permite representações _detached_, _enveloping_ e _enveloped_.
## pdfsig
---
PDF Signature
- Um CMS detached é inserido dentro da estrutura de dados do PDF.
- O conteúdo assinado pelo CMS inclui todos os bytes do PDF, menos o bloco de bytes do próprio CMS.