---
aliases:
  - Protocolos Criptográficos
  - Protocolos de Criptografia
tags:
  - Auth
  - Crypto
---
Existe uma variedade muito grande de ataques que precisam ser levados em consideração
- como escutas (eavesdropping), roubos de dados, alterações de dados (tampering) e personificação (impersonation).
- Criptografia por si só __não__ protege de todos esses ataques

Protocolos de segurança são fundamentais para estabelecer confiança em comunicações via redes de computadores
- Definem um conjunto de procedimentos para assegurar que os dados transmitidos sejam seguros
    - confidencialidade, integridade, autenticidade, etc.
- Através deles, é possível:
    - negociar algoritmos a serem utilizados;
    - autenticar os participantes da comunicação;
    - fazer um acordo seguro de chaves
        - (de sessão, de cifragem, etc.);
    - estabelecer uma comunicação segura;
    - entre outros.
# Autenticação Mútua
---
Permite que os dois lados de um canal de comunicação verifiquem a identidade um do outro
- Entre dois indivíduos, entre cliente e servidor, conexões entre dispositivos, etc.
- Se preocupam com troca de chaves, confidencialidade e temporalidade
- Podem ser baseado em chave assimétrica, simétrica ou ambos
## Autenticação Mútua Simétrica
---
Partes A e B desejam compartilhar uma chave simétrica entre si
- Para isso, é necessário uma 3ª parte confiável com quem anto A quando B compartilham uma chave simétrica e que garante que ambos são quem alegam ser.
- 2 Etapas:
    1. Acordo de Chave Simétrico
    2. Autenticação de ambos os lados
### Needham-Schroeder Shared Key 
---
Busca distribuir a chave de sessão $K_{AB}$ para as partes __A__ e __B__.
- Essa chave é oriunda de um __KDC__ (_Key Distribution Center_), uma 3ª parte confiável
- As partes interessadas em comunicar-se compartilham 1 chave simétrica cada com o KDC ($K_A \text{ e } K_B$).
- Funciona através de um _Nonce_, cuja cifragem e decifragem permite confirmar a identidade, gerado por cada parte

Algoritmo
1. ___A___ pede ao KDC uma chave para falar com ___B___.
    1. $A \text{ --> } KDC: A || B || N_A$.
    2. Envia seu próprio id, o de B e um Nonce próprio.
2. KDC retorna a chave $K_{AB}$ e um ticket, cifrados
    1. $KDC \text{ --> } A: E( K_A, \quad [K_{AB} || B || N_A || \quad E(K_B, \quad [ K_{AB} || A ] ) \quad ] )$.
    2. Envia a chave e o ticket cifrados com a chave de A, além dos dados da comunicação para evitar engano
    3. o ticket é também cifrado com a chave de ___B___.
3. ___A___ encaminha ao ___B___ o ticket gerado pelo KDC
    1. $A \text{ --> } B: E(K_B, \quad [K_{AB}, \quad A])$.
    2. Depois de decifrar usando $K_A$ e separando a chave, id, nonce e ticket, envia só o ticket cifrado (com $K_B$)
4. Handshake: ___B___ testa se o ___A___ conhece a chave $K_{AB}$.
    1. $B \text{ --> } A: E(K_{AB}, \quad N_B)$.
    2. ___B___ decifra o ticket para descobrir a chave $K_{AB}$ e o id de ___A___, gera um nonce e o cifra com $K_{AB}$ e envia.
5. Handshake: ___A___ responde ao teste
    1. $A \text{ --> } B: E(K_{AB}, \quad N_B + 1)$.
    2. ___A___ decifra o nonce, incrementa, cifra de novo com $K_{AB}$ e envia de volta

 Ataque de replay
 - Se um atacante descobre uma chave antiga, ele pode re-enviar o passo 3 para ___B___ se passando por ___A___.
     - Não revogação de chaves de sessão
     - Execução por tempo indeterminado
 - Se ___B___ não guardou todos os _nonce_/chaves usados com ___A___, pode cair nesse ataque
### Denning-Sacco
---
Solução para o Ataque de Replay: Timestamp T
- Evita p problema de executar por tempo indeterminado
- Requer relógios sincronizados
- Não sincronia pode gerar ataques de replay

Algoritmo:
1. $A → KDC: A || B$.
    1. Pedido de início da comunicação
2. $KDC → A: E(K_A,[K_{AB}|| B || T || E(K_B,[K_{AB}|| A || T])])$.
    1. Além da chave e ticket, inclui um ___timestamp___
3. $A → B: E(K_{B},[K_{AB}|| A|| T])$.
    1. ___A___ reencaminha o ___timestamp___, que é parte do ticket
4. $B → A: E(K_{AB},N_B)$.
    1. ___B___ ainda envia o mesmo nonce cifrado, se verificar que o ___timestamp___ é próximo o bastante
5. $A → B: E(K_{AB},N_B+1)$.
### Kerberos
---
Modelo cliente-servidor baseado em _tickets_.
- Além de autenticação mútua, protege contra vazamentos e ataques de repetição, usando Cifragem e timestamp

```mermaid
stateDiagram
    direction LR
    U: Usuário
    AS: Servidor de Autenticação
    DB: Kerberos DB
    TGS: Servidor de Tickets (TGS)
    H: Provedor do Serviço
    
    U --> AS: Pedir ticket para outro ticket (TGT)
    AS --> DB: Auth
    DB --> AS: Ticket
    AS --> U: TGT + Chave de Sessão
    
    U --> TGS: Pedir o Ticket de Serviço
    TGS --> U: Ticket de Serviço + Chave de Sessão
    
    U --> H: Pedir o Serviço
    H --> U: Serviço de Autenticação
```

Algoritmo
1. Usuário se loga na _estação de trabalho_ e requisita o serviço
2. o _Servidor de Autenticação_ (___AS___) verifica se o usuário tem direito de acesso à base de dados _Kerberos_, cria uma chave de sessão e um _ticket_ para pedir um ticket de serviço. O resultado é enviado _encriptado_ com uma chave derivada da _senha_ do usuário
3. Localmente, o usuário recebe um prompt pela sua senha da decifrar o ticket e chave de sessão; para então enviar ao _Ticket-Granting Server_ (___TGS___) um pedido por um _ticket de serviço_ para ___cada___ serviço desejado.
    1. O pedido contém o ticket recebido e um autenticador com o nome, endereço da rede e o _timestamp_.
4. O ___TGS___ decifra o pedido, verifica a requisição e cria um ticket para cada serviço requisitado; enviando o ticket correspondente e a chave da sessão em resposta.
5. A estação de trabalho envia o ticket e autenticador para o provedor do serviço, para cada sessão do serviço.
6. O provedor verifica o ticket + autenticador e concede acesso ao serviço de autenticação
    1. Se o serviço requer autenticação mútua, envia também um autenticador de si.

Possibilidades de ameaças:
- Atacante consegue acesso a uma workstation e finge ser um outro usuário
- Atacante muda o endereço de rede de uma workstation para impersonar outra workstation
- Atacante ouve as trocas de mensagens de outros usuários para fazer ataque de replay para conseguir acessar serviços ou atrapalhar operações
## Autenticação Mútua Assimétrica
---
Usada principalmente para distribuir chaves de sessão simétricas
- Evita a necessidade de um 3º.
- Criptografar Assimetricamente é ineficiente, então não cifrará todos os dados

***Protocolo de Merkle***:
- Versão simplificada do Diffie Hellmann
- Não é necessário que ambas as partes deduzam a mesma chave simétrica, basta 1 dos lados gerar a chave de sessão ($K_S$) e mandar ela cifrada com a chave pública do outro, que decifrará com sua chave privada.
    - Esquema simples
    - $K_S$ precisa ser descartada depois
- Não garante autenticação mútua nem previne _man-in-the-middle_.
### Needham-Schroeder Public Key
---
Visado para aumentar a segurança do protocolo de _merkle_:
- Tanto A quanto B possuem respectivas chaves públicas PU e privadas PR
- Garante autenticação mútua e confidencialidade no compartilhamento de uma chave de sessão
- não há garantia externa de que a chave pública realmente pertence ao destinatário.
    - Exigiria algo como uma tabela inviolável de chaves públicas e ids para garantir
- Execução por tempo indeterminado

Algoritmo:
1. o _Iniciador_ ___I___ envia para o _Receptor_ ___R___ um nonce $N_I$ e seu id $ID_I$ cifrados com a a chave pública de R $PU_R$.
    1. ___I___ --> ___R___: $E(PU_R, [N_I || ID_I])$.
2. o receptor responde devolvendo $N_I$ e seu próprio nonce $N_R$ cifrados com a chave pública do iniciador $PU_I$.
    1. ___R___ --> ___I___: $E(PU_I, [N_I || N_R])$.
3. o iniciador devolve só o nonce do receptor $N_R$ cifrado com $PU_R$.
    1. ___I___ --> ___R___: $E(PU_R, N_R)$.
4. Com ambos tendo se autenticado mutuamente, o iniciador envia a chave de sessão $K_S$ cifrada com sua chave privada $PR_I$, em uma mensagem cifrada com $PU_R$.
    1. ___I___ --> ___R___: $E(PU_I, E(PR_I, K_S))$.
### TLS
---
Transport Layer Security
- Serviço de propósito geral implementado como um conjunto de protocolos
    - Garante confidencialidade, integridade e autenticidade das comunicações
- Fica entre a camada de transporte (TCP) e a camada de serviços
    - Sucessor do SSL (Secure Sockets Layer)
- Essencial para transações online e proteção de dados
    - A identidade das partes é autenticada usando criptografia de chave pública.
        - Pode ser mútua ou pelo menos pelo lado do servidor
    - Conexão privada ao compartilhar uma chave de sessão simétrica e utilizá-la para criptografar os dados transmitidos
- É possível verificar a integridade de cada mensagem transmitida.

Algoritmo
1. Cliente e servidor se apresentam e decidem os algoritmos criptográficos que serão utilizados
    1. RSA, SHA, ...
2. Servidor se autentica para o cliente com seu certificado digital ___PK___.
    1. S --> C: $[ PK, sig_{CA}(PK) ]$.
3. Cliente verifica a validade do certificado ___PK___.
4. Cliente e Servidor começam o processo de acordo de chaves
    1. C --> S: $y = E_{PK}(MS)$.
        1. Cliente envia a mensagem _MS_ usada para gerar as chaves cifrada com o certificado do servidor
    2. $MS = D_{PK}(y)$.
        1. Servidor decifra e encontra MS
    3. $K_1, K_2 = KDF(MS)$.
        1. Ambos conseguem gerar as chaves a partir de ___MS___.
5. Continuam a comunicação de forma cifrada usando a chave escolhida/calculada

Protocolos Definidos: Usados junto ao cabeçalho TCP
- ___Record Protocol___:
    - confidencialidade através da cifragem
        - Fragmenta a mensagem em blocos
        - protege os blocos
        - transmite o resultado
    - integridade utilizando MACs
        - Verifica, decifra e combina os dados recebidos,
        - depois encaminha para o usuário
- ___Change cipher spec___:
    - mensagem de 1 byte que sinaliza que o conjunto de cifras a ser usado nesta conexão deve ser atualizado.
- ___Alert protocol___:
    - Usado para notificar erros ou eventos importantes durante a sessão TLS.
    - alertas são comprimidos e cifrados de acordo com o estado atual da comunicação
    - níveis:
        - warning(1), fatal(2) e (255)
    - descrição:
        - Uma enum descrevendo o erro;
    - classes:
        - _closure alerts_:
            - indicam que a conexão será finalizada/cancelada
        - _error alerts_:
            - enviado pela parte que detectou o erro.
            - Ambas as partes devem imediatamente finalizar a conexão
- ___Handshake protocol___:
    - Uma negociação dos parâmetros de segurança de uma conexão
        - Utilizado antes de qualquer transmissão de dados
    - Consiste em uma série de mensagens trocadas entre cliente e servidor
        - Cliente e servidor se autenticam um para o outro e definem os algoritmos criptográficos que serão usados
    - Cada mensagem trocada tem os campos como tipo, tamanho e conteúdo
    - É o principal algoritmo para o TLS
        - muitas vezes TLS é usado para referir-se só ao handshake

___Cipher Suites___:
- Combinações de algoritmos de criptografia utilizados pelo TLS para garantia de uma conexão segura
- _Cifragem_:
    - TLS_AES_128_GCM_SHA256
    - TLS_AES_256_GCM_SHA384
    - TLS_CHACHA20_POLY1305_SHA256
- _[Assinatura digital](Digital-Signatures.md)_:
    - rsa_pkcs1_sha256
    - rsa_pss_rsae_sha256
    - ecdsa_secp256r1_sha256
#### Handshake
---
___Client Hello___:
- versão do TLS compatível
- conjuntos de algoritmos criptográficos compatíveis
    - grupos suportados para EC
    - algoritmos de [assinatura](Digital-Signatures.md)
- string de bytes aleatórios

___Server Hello___:
- certificado SSL do servidor
- algoritmos criptográficos escolhidos
- string de bytes aleatórios

___Autenticação___:
- cliente verifica o certificado SSL do servidor com a AC que o emitiu
- Isso garante a interação com o verdadeiro proprietário do domínio

___Acordo de Chaves___:
- cliente envia uma pré-master secret cifrada com a chave pública do servidor
- a pré-master secret é utilizada pelo cliente e servidor para gerarem a mesma chave de sessão
- Comunicação é cifrada a partir daqui

```mermaid
sequenceDiagram
    actor C as Cliente
    participant S as Servidor
    C->>+S: SYN
    S-->>-C: SYN ACK
    Note over C,S: TCP (50 ms)
    
    C->>+S: Client Hello
    S-->>-C: Server Hello <br/> Certificate ServerHelloDone
    C->>+S: ClientKey Exchange <br/> Change ChiperSpec <br/> Finished
    S-->>-C: Change ChiperSpec <br/> Finished
    Note over C,S: TLS (110 ms)
    
```

Alternativas:
1. ___ephemeral Diffie-Hellman___:
    - servidor envia o seu certificado e junto dele a [assinatura](Digital-Signatures.md) de todas as mensagens até aqui
    - cliente verifica a assinatura e certificado
    - cliente envia parâmetros DH para para o servidor
    - cliente e servidor calculam a chave de sessão usando DH
2. ___Modo 0-RTT___:
    - Ocorre caso cliente e servidor já tenham se conectado antes
    - derivam outra chave secreta a partir das informações da primeira sessão
    - não há necessidade de comunicação para handshake
#### HTTPS
---
HTTP over SSL:
-  combinação de SSL com HTTP para a implementação de uma comunicação segura entre browser e servidor web.
- HTTPS cifra as seguintes informações:
    - URL
    - conteúdo da comunicação entre cliente e servidor
    - dados preenchidos pelo usuário
    - cookies
    - cabeçalhos HTTP
- HTTP utiliza a porta 80 enquanto o HTTPS utiliza a 443 
### IPSec
---
Adiciona criptografia ao protocolo IP:
- Garantia de integridade, autenticidade e confidencialidade dos pacotes
- Normalmente utiliza a porta 500
- opera na camada de rede, não na de transporte como o TLS

Visão Geral:
- Emissor inicia uma transmissão para o destinatário utilizando IPSec
- Emissor e destinatário negociam os requisitos para o estabelecimento de uma conexão segura
    - Algoritmos, chaves, e outros parâmetros do protocolo SA
- Pacotes são enviados e recebidos de forma criptografada
    - decifragem, verificação de integridade e autenticidade são feitas
- Conexão IPSec é encerrada
### SSH
---
Secure Shell (SSH):
- permite o acesso e gerenciamento de dispositivos remotos de maneira segura
- Normalmente baseado em uma arquitetura cliente/servidor
    - Pode ser P2P
    - o default é usar a porta 22

Visão geral:
1. Um cliente inicia uma conexão SSH em um servidor
2. Cliente e servidor negociam algoritmos e estabelecem uma chave de sessão
3. Uma autenticação do servidor é feita
4. Cliente envia suas credenciais (login/senha) para autenticação no servidor
5. A partir daqui, a conexão SSH é estabelecida e está pronta para uso
## S/Mime
---