---
aliases:
  - Certificado Digital
  - Certificados Digitais

tags:
  - Auth
  - Publick-Key
---
Em um protocolo de [assinatura](Digital-Signatures.md), ou mesmo qualquer criptografia de chave pública, é necessário validar que a chave pública pertence ao destinatário:
1. É necessário uma Autoridade confiável para verificar a identidade do destinatário e a vinculá-la com a sua chave pública
2. Isso é feito através de um ___certificado digital___.
3. O certificado deve ser acessível pelo emissor para permitir a validação da identidade.
4. Baseados em [Criptografia de Chave Pública](Asymmetric-Cryptography.md) e [Assinaturas Digitais](Digital-Signatures.md), seguindo o padrão X.509

```mermaid
flowchart TD
   CA([Autoridade
   _Certificada_])
   A([Emissor - A])
   B([Receptor - B])
   
   A -- PUa --> CA
   B -- PUb --> CA
   
   CA -- Ca --> A
   CA -- Cb --> B
```
- $C_a = E(PR_{auth}, [T_1 || ID_{a} || PU_{a}])$.
- $C_b = E(PR_{auth}, [T_1 || ID_{b} || PU_{b}])$.

```mermaid
flowchart LR
    A([Emissor A])
    B([Receptor B])
    A -- Ca --> B
    B -- Cb --> A
```

Requisitos
- Qualquer participante pode ler o certificado e determinar o nome e a chave pública do seu dono.
- Qualquer participante pode verificar que o certificado foi gerado pela autoridade confiável e não é falsificado
- Apenas a autoridade confiável pode gerar certificados
- Qualquer participante pode verificar a validade do certificado
## Geração de certificados X.509
---
define a estrutura do certificado e protocolos de autenticação
- não requer o uso de algoritmos de assinatura digital ou de hash específicos

```mermaid
graph TB
    
    subgraph Criar Certificado Digital
        H1[Hash]
        E[Criptografar]
        A1[Hash da Assinatura]
        K1[Chave Privada sk da AC]
    end
    
    subgraph msg
        C1[ID do Receptor
        ---
        Chave Pública do Receptor
        ---
        Informação da AC]
        C2[Certificado Assinado]
    end
    
    subgraph Verificar a Chave Pública com o Certificado
        H2[Hash]
        D[Descriptografar]
        A2[Hash da Assinatura]
        A3[Hash da Assinatura]    
        K2[Chave Pública pk da AC]
    end

    C1 -- Certificado Não Assinado --> H1
    H1 -- Hash do Certtificado Não Assinado --> A1
    K1 --> E
    A1 -- Geração da Assinatura --> E
    E --> C2
    
    C1 --> H2
    
    C2 --> D
    D --> A3
    H2 --> A2
    K2 -- Recuperar o Hash --> D
    
    A2 <-- =?= --> A3
```

Principais campos de um certificado:
- ___Version___: versão do formato do certificado.
- ___Certificate serial number___: inteiro que identifica unicamente o certificado na AC que o emitiu
- ___Signature algorithm identifier___: algoritmo usado para assinar o certificado
- ___Issuer name___: identificação da AC que criou e assinou
- ___Period of Validity___: datas de emissão e validade
- ___Subject name___: nome do dono do certificado
- ___Subject's public key info___: chave pública, identificador do algoritmo e os parâmetros
- ___Issuer unique identifier___: identificador único da AC
- ___Subject unique identifier___: identificador único do usuário
- ___Extensions___: conjunto de campos com informações adicionais
    - Cada extensão contém um identificador (OID), um indicador de criticidade, e o valor da extensão.
    - Divididas em três categorias:
        - _Informações de chave e política_: informações adicionais sobre as chaves do emissor e do sujeito, e indicadores da política do certificado;
        - _atributos do certificado do sujeito e emissor_: trazem informações adicionais sobre o sujeito e emissor, que reforçam sua identidade;
        - _restrições do caminho de certificação_: permitem que especificações de restrição sejam incluídas em certificados emitidos por AC's para outras AC
- ___Signature___: [Assinatura](Digital-Signatures.md) aplicada em todos os outros campos do certificado
### Certificado de Atributo
---
É possível associar atributos de uma entidade nas extensões do seu certificado
- porém, isso aumenta o tamanho do certificado
- além disso, se o atributo deixa de ser válido, o certificado se torna inválido

Um __certificado de atributo__ vincula atributos específicos a uma identidade
- ao invés de vincular uma chave pública a uma identidade
    - ou seja, não contém a chave pública
- Utilizado para atribuir permissões, funções, qualificações a uma entidade
    - exemplo: profissão, cargo atual, etc.
    - Se a entidade deixar de possuir o atributo (demissão, mudança de cargo, etc), basta revogar o certificado de atributo, sem revogar o seu certificado X.509
- Geralmente é associado a um certificado digital de chave pública
- 

Elementos:
- ___holder___: referencia a identidade do dono do certificado
- ___issuer___: autoridade que emitiu o certificado
- ___signature___: o certificado de atributos é assinado digitalmente pelo _issuer_.
- ___attrCertValidityPeriod___: validade do certificado de atributos
- ___attributes___: sequência de atributos
## Autoridade Certificadora (AC)
---
Cada AC tem um par de chaves
- chave privada usada para assinar certificados
- chave pública usada para verificar assinaturas

Seu papel consiste em:
- Verificar a identidade do dono do par de chaves
- Emitir um certificado digital, que vincula dono à chave pública
    - verifica a identidade do usuário
    - assina o certificado com a sua chave privada
    - assinando esses certificados com a sua chave privada
- Revogar certificados
    - e consequentemente manter a lista de certificados revogados (___LCR___)

___Carimbo do Tempo___:
- é um selo que atesta o momento exato em que um evento aconteceu
    - Exemplo: momento em que um documento foi criado e/ou recebeu a assinatura digital
- Emitido por Autoridades Certificadoras de Tempo (___ACT___'s)
- Contém data e hora em que o carimbo foi gerado e a assinatura digital da ACT
- Aplicações:
    - verificar que uma assinatura digital foi criada antes que o certificado correspondente tenha expirado ou tenha sido revogado (validade de longo prazo)
    - garantir a integridade e validade temporal de documentos legais, contratos digitais, etc.
#### Autoridade de Registro (AR)
---
Componente opcional que pode auxiliar a AC em atividades administrativas
- Seu papel consiste em:
    - Verificar a identidade e cadastrar os usuários
    - Encaminhar solicitações de certificados às __AC__'s
- Responsável pela interface entre usuário final e __AC__.
### Verificação de Certificados
---
1. Receptor distribui o seu certificado em algum momento.
2. Emissor não precisa confiar no Emissor, só na ___AC___.
    1. possui uma lista de chaves públicas de ___AC___'s que ela confia
3. Emissor _verifica_ a [assinatura](Digital-Signatures.md) contida no certificado do Receptor com a _chave pública_ da ___AC___.
    1. caso haja modificações nas informações do certificado, Alice consegue identificar
4. Caso haja uma rede de AC's:
    1. Deve-se validar todo o caminho/cadeia de certificação até a âncora de confiança (AC raiz)
    2. Para cada certificado no caminho, é verificado:
        - a assinatura do certificado
        - a data validade do certificado
        - se o certificado não foi revogado
            - verificação da LCR ou OCSP
        - se o issuer do certificado atual é igual ao subject name do certificado anterior no caminho
        - verificação das políticas do certificado
        - verificação de extensões, como a de key usage ou outras extensões críticas
5. Emissor não guarda a lista de todos os certificados dos seus pares
    1. apenas as chaves das ACs que confia
6. ao chegar um novo certificado:
    1. verifica, usa e descarta
### Revogação de certificados
---
Existem situações onde deseja-se invalidar um certificado antes do seu prazo de expiração, por vários motivos:
- Comprometimento da chave privada
- Alterações nos atributos ou permissões do titular
- Certificado emitido incorretamente
- Término do relacionamento entre entidade e AC

A AC mantém a Lista de Certificados Revogados (LCR) emitida por ela
- Emitida periodicamente
    - O link para a LCR está disponível nas extensões do certificado
- Contém emissor, data de criação, data programada da próxima emissão de LCR, lista de certificados revogados
- Problema:
    - LCRs crescem muito rápido
    - Tempo entre pedido de revogação e emissão da nova LCR
- Solução:
    - Utilização de um Protocolo de Status Online de Certificados (OCSP)
    - Permite a verificação em tempo real do status do certificado
    - Resposta compacta e assinada pela AC