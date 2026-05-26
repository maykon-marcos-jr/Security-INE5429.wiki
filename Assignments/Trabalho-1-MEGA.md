<div class="LOGOs" style="text-align: center; display: flex; margin: 0 0; gap: 60px;">
  <div class="image-container">
    <img src="Assignments/images/UFSC.png" alt="UFSC" style="flex: 1;width: 100%;   height: 150px;">
  </div>
  <div>
    <p>Universidade Federal de Santa Catarina<br>Centro Tecnológico<br>Departamento de Informática e Estatística<br>Ciência da Computação<br>INE5429 - Segurança em Computação</p>
  </div>
  <div class="image-container">
    <img src="Assignments/images/CTC.png" alt="CTC" style="flex: 1;width: 100%;   height: 150px;">
  </div>
</div>

<div>
    <h1 style="text-align: center">Análise de Segurança sobre a Plataforma de Nuvem Pessoal MEGA</h1>
    <p style="text-align: center"> Maykon Marcos Junior</p>
</div>

<div style="page-break-after: always;">
    <p style="text-align: center">Florianópolis<br>2026</p>
</div>


## 1.0 - Introdução

A plataforma MEGA é um sistema de armazenamento em nuvem e compartilhamento de dados que se destaca, mesmo comparada a alternativas como Google Drive, ao adotar o modelo **Privacy by Design**, em que nem o próprio MEGA detém as chaves de acesso.

Disponível em todas as principais plataformas, seus mais de 250 milhões de usuários podem armazenar, com versionamento opcional, e compartilhar dados com um usuário específico ou mesmo torná-los públicos sem comprometer a exclusividade de outros dados.

O sistema também oferece recursos adicionais, como um sistema de chat, ligações, VPN, gerenciador de senhas e de sincronização automática de arquivos locais.

Entretanto, o escopo deste trabalho delimita-se ao sistema principal de armazenamento e compartilhamento de dados.
## 2.0 - Ativos

No MEGA, a segurança não reside no perímetro do servidor, mas na hierarquia de chaves. O fluxo de ativos funciona de forma encadeada:

**Dados Armazenados**:
- Sendo a privacidade um de seus pontos de venda, é esperado que vários usuários escolham armazenar dados sensíveis na plataforma.
- Sua relevância é sobretudo para os usuários que, por qualquer razão, não querem que tais dados sejam divulgados, mas também para o modelo de confiança da empresa, que perderia muito de seu valor de mercado sem esse ponto  
- Podendo sofrer com fraudes e chantagens devido ao comprometimento
    - Ou prejuízo direto se os dados em si forem insubstituíveis. 
- Os dados em si são armazenados com criptografia de chave **AES-128** simétrica em servidores Neo-Zelandeses, disponibilizados pelo website e, opcionalmente, sincronizados em todos os dispositivos escolhidos.
**_Master Key_**:
- O ativo mais crucial, pois permite acesso a todos os outros ativos, bem como exercer controle sobre a conta,
    - podendo ler, baixar, excluir e compartilhar dados como se fosse o devido dono
    - substituir a senha principal, excluindo o dono original
- Perder essa chave equivale a perder acesso a conta em si e tudo contido nela (e não compartilhado) definitivamente.
- gerada a partir da senha do usuário
    - portanto a senha é quase igualmente crucial,
    - já que a senha e o mecanismo gerador da chave permitem replicar a chave
- A senha do usuário nunca é enviada ao servidor.
    - Ela passa por um processo de derivação local randômica usando **PBKDF2**.
        - O cliente gera a _Master Key_ de 128 bits com o CSPRNG (Cryptographically Secure Pseudorandom Number Generator) nativo do cliente
        - Também vai gerar um outro valor randômico de 128 bits
        - $Salt = SHA\_256( 'mega.nz'\ ||\ Padding\ ||\ Cliente\ Random\ Value)$
        - $Derived\ Key = PBKDF2\_HMAC\_SHA\_512( Password,\ Salt,\ Iterations,\ Length )$
            - Os primeiros 128 bits da _Derived Key_ são usados também como _Derived Authentication Key_
        - $Encrypted\ Master\ Key = AES\_ECB( Derived\ Key,\ Master\ Key)$
        - $Hashed\ Authentication\ Key = SHA\_256( Derived\ Authentication\ Key)$
            - Sós os primeiros 128 bits são usados
    - Apenas o _Client Random Value_ (128 bits / 16 Bytes), _Encrypted Master Key_ (128 bits / 16 Bytes) e a _Hashed Authentication Key_ (128 bits / 16 Bytes) são enviados ao registrar a conta, nunca a _Master Key_
- Segue o protocolo de _Zero Knowledge_, em que mesmo o servidor principal jamais tem acesso a todos os componentes necessários para gerar a chave privada, que permanece local e sob o controle do usuário
**Token de Sessão**:
- Permite acesso à conta sem reentrada de senha, possibilitando acesso total à conta de maneira similar ao comprometimento da chave mestra, ainda que só durante a sessão.
**Chave de Compartilhamento**:
- Permite acesso persistente aos arquivos contemplados pelo compartilhamento, leitura e cópia.
**Identidade Digital**:
- Inclui emails, endereço e logs de IPs, dentre outros rastros digitais.
- Permite inferências sobre o usuário (e como ele passa seu tempo) que poderiam violar sua anonimidade.
**Metadados dos Arquivos**:
- Embora os arquivos em si sejam criptografados, os metadados não são,
- Eles podem igualmente conter informação sensível, especialmente se pertencem a um arquivo local importado.
**Código do Aplicativo Cliente**:
- Embora o servidor MEGA seja de código fechado, todos os aplicativos clientes são de código aberto, bem como o SDK.
- E, seguindo os princípios de E2EE e ZK, a criptografia acontece sobretudo nesses clientes, então a injeção de código malicioso poderia permitir inclusive a captura da senha principal.
## 3.0 - Adversários

**Cibercriminosos/Phishers**:
- Buscam normalmente obter dados sensíveis, seja para a prática de Ransomware ou para comercializar os dados por outras vias
- Atuam sobretudo por engenharia social, credential stuffing (se aproveitando de reuso de senhas/usernames), _keyloggers_ e vários _malware_ para obter credenciais ou metadados.
- Normalmente não possuem recursos para tentar ataques por força bruta, necessitando obter credenciais de um usuário por subterfúgios
**Usuários Maliciosos**:
- Que desejem, por exemplo, tirar proveito do armazenamento de grande porte e compartilhamento para usar o MEGA como um serviço privado e ilícito de Streaming transferindo os custos e responsabilidade legal.
- Possuem uma conta válida, com possibilidade de fazer todo e qualquer uso esperado ou inesperado da plataforma, como injetar código nos metadados.
- Além de acesso a todos os aplicativos-clientes (tanto por uso quanto por serem de código aberto), que executam localmente.
**Usuários Negligentes**:
- Ao perder acesso à senha principal, já que a política do MEGA não permite links para recuperar contas, todos os dados da conta tornam-se inacessíveis.
- Também poderiam compartilhar links com permissão de escrita a alguém que por sua vez compartilhe com usuários maliciosos, que alterem o arquivo ou o copiem sem o consentimento do dono.
**Agências Governamentais**:
- Em meio a um assunto de interesse nacional ou investigação criminal, é comum haver solicitações de violação de privacidade de um usuário suspeito de conduta ilegal.
- Possuem alta capacidade técnica, atuando principalmente nos metadados e Identidade Digital, além de poder legal para forçar os responsáveis pelo sistema a disponibilizar informações que possuírem.
- Em teoria, são também limitados por seu poder legal, se comparados aos outros adversários, sem autorização para infringir as regulamentações vigentes. Precisam respeitar as leis do país sede dos dados (Nova Zelândia)
**Insiders Maliciosos**:
- Em busca de sabotagem ou espionagem industrial para obter vantagens para um concorrente, ou roubar dados internos para chantagem e/ou ransomware.
- Possuem acesso não só a todos os clientes (inclusive capazes de inserir falhas em uma atualização de qualquer um deles) como à infraestrutura do servidor, ou ainda acesso aos computadores onde os dados são armazenados, sendo capazes de deletá-los.
## 4.0 - Gerenciamento de Risco

Diferente de sistemas tradicionais, no MEGA o risco de **vazamento direto pelo servidor** é baixo, mas o risco de **perda definitiva de dados** é alto.

A probabilidade de um atacante descriptografar arquivos diretamente nos servidores é virtualmente nula, dada a robustez do AES-128.
Entretanto, a probabilidade de **sequestro de contas via Phishing ou Credential Stuffing** é alta e constante.
Isso permitiria a interceptação ou recriação da _Master Key_ no momento da derivação via PBKDF2 antes mesmo de qualquer criptografia ocorrer.

Mesmo para um **insider malicioso**, que é menos comum, comprometer o código-fonte servido aos navegadores é a maior ameaça crítica.
O acesso físico aos servidores que armazenem os dados é pouco rentável sem as chaves de criptografia e a possibilidade de backups do usuário também tornam a deleção inefetiva, então o risco é baixo.

Entretanto

Quanto ao custo de ataques bem sucedidos, existem custos diretos e indiretos.

Em termos financeiros diretos, uma falha que permitisse o acesso a dados descriptografados resultaria em multas pesadas baseadas no **GDPR (Regulamento Geral sobre a Proteção de Dados)** da União Europeia e no **Privacy Act** da Nova Zelândia.

Já o custo de remediação técnica de um _Supply Chain Attack_ (como a substituição de todo o código JavaScript distribuído via navegador) exigiria auditorias externas massivas e uma reconstrução da confiança na infraestrutura de distribuição.

Ainda assim, o ativo mais valioso do MEGA é a **reputação de privacidade inexpugnável**.

Se a arquitetura _E2EE_ for comprometida — seja por uma vulnerabilidade no protocolo de troca de chaves (como as discussões teóricas levantadas no estudo _MEGA-Awry_ $^5$) ou por uma colaboração forçada com governos que resulte em um _backdoor_ — a plataforma perderia sua base de usuários quase instantaneamente.

Em menor escala, se o uso da plataforma para distribuir conteúdo ilícito tornar-se amplamente difundido, a imagem da companhia sofreria pesadamente (sem contar a possível represália legal e pressão para encerrar tais atividades).

Portanto, o gerenciamento de risco no MEGA prioriza a integridade do código e a proteção do endpoint do usuário, bem como recomendar medidas de segurança e compelir a aderência às regulamentações.
## 5.0 - Contramedidas

Para o MEGA, as medidas contra a violação gravitam em torno de uma premissa única:
uso pioneiro (desde 2013) de criptografia de ponta a ponta (_E2EE_) sob controle do usuário (_Zero-Knowledge Encryption_), ou _UCE_ (_User Controlled Encryption_).

Suas medidas dividem-se em técnicas e não técnicas:

No **campo técnico**, a principal barreira é a **Criptografia Lado-Cliente**.

A plataforma é projetada para transferir a autoridade (e a responsabilidade) da segurança para o usuário final.
Ela utiliza um sistema sofisticado de múltiplas chaves AES-128 para criptografar os dados e PBKDF2 para derivar a Master Key a partir da senha do usuário, garantindo que as chaves e senhas nunca sejam enviadas ao servidor.

Essa proteção estende-se ao compartilhamento, onde as chaves enviadas são exclusivas do que é compartilhado, podem ser de acesso exclusivo para outra conta MEGA, terem tempo limite de uso e ainda é possível enviar as chaves separadas dos dados.

São também disponibilizadas e fortemente recomendadas mecanismos de Autenticação de 2 Fatores (2FA), que aplicam-se não só ao login como a qualquer modificação sensível da conta, reduzindo o impacto de credenciais por negligência e _keyloggers_.

Mesmo contra a falha ou sabotagem de um servidor de armazenamento, o sistema de sincronização local, backup e versionamento ofertados permitem a recuperação de dados (contanto que o usuário detenha as credenciais).

Outra medida técnica essencial é a oferta de extensões para navegadores e aplicativos desktop;
estas funcionam como uma contra-medida contra ataques de injeção de código, pois o código de criptografia é executado localmente a partir de um binário assinado, em vez de ser baixado do servidor a cada sessão (como ocorre na versão web).

No campo das **contra-medidas não técnicas**, o MEGA adota a transparência como pilar de confiança.

**Mecanismos Legais e Transparência**:
A empresa publica relatórios de transparência anuais detalhando solicitações judiciais.
Devido à sua arquitetura, a resposta padrão a essas solicitações é a entrega de dados criptografados (ilegíveis) e metadados, reforçando a impossibilidade técnica de cumprimento de ordens de descriptografia.
Embora não divulgue dados protegidos, denúncias quanto a conteúdo ilícito sendo distribuído acontecem e são atendidas em conformidade legal (meramente bloqueando o compartilhamento dos dados denunciados até que a decisão seja contestada).

**Procedimentos de Recuperação**:
O sistema de **Chave de Recuperação** é uma contra-medida de disponibilidade, mesmo quanto à pressão legal para divulgar dados privados.
Como o MEGA não armazena senhas, ele obriga o usuário a ser o guardião de sua própria "saída de emergência" e não pode ser obrigado a revelar o que não sabe.

**Incentivos e Auditoria**:
MEGA mantém um **Vulnerability Reward Program (VRP)** ativo, incentivando pesquisadores globais a reportarem falhas em seu código aberto (SDK e Apps).
Isso serve como uma auditoria contínua e pública, essencial para um sistema que se propõe a ser "Conhecimento Zero".    

A efetividade dessas medidas é alta contra ataques externos ao servidor, mas apresenta uma falha crítica na **dependência da higiene digital do usuário**:
se o usuário negligencia a 2FA ou perde sua chave de recuperação,
tornam-se o próprio carrasco da disponibilidade dos dados.
## 6.0 - Custo vs. Benefício

A implementação de uma arquitetura tão rígida de segurança impõe custos operacionais e de usabilidade que seriam inaceitáveis para provedores de nuvem convencionais.

O **custo direto** mais evidente para o MEGA é a **carga computacional no lado do cliente**. 
Processar criptografia pesada diretamente no navegador ou no celular exige maior poder computacional e energia, o que pode degradar a experiência em dispositivos de baixo desempenho.

Como cada arquivo no MEGA é cifrado com uma chave única, o custo de armazenamento por Gigabyte é inerentemente maior.
Além disso, há o custo de infraestrutura para manter redundância de dados criptografados sem a possibilidade de realizar **deduplicação global** (uma técnica comum no Google Drive para economizar espaço ao armazenar apenas uma cópia de um arquivo popular entre vários usuários).

Os **custos indiretos** manifestam-se na **perda de funcionalidades e produtividade**.
O MEGA sacrifica recursos como a busca por palavras-chave dentro de documentos ou a visualização prévia de arquivos de forma rápida, já que o servidor não consegue "ler" o conteúdo para indexá-lo.
O maior custo indireto, porém, é o de **suporte ao cliente**.
A política de não recuperação de senhas gera usuários que perdem acesso permanente aos seus dados, resultando em insatisfação e abandono.


O **benefício**, por outro lado, justifica o investimento ao posicionar o MEGA em um nicho de mercado premium e seguro.
Ao adotar o modelo E2EE, o MEGA obtém uma "imunidade técnica" contra responsabilidades legais sobre o conteúdo armazenado:
eles não podem ser compelidos a filtrar conteúdo que não conseguem ver.

O equilíbrio custo/benefício é, portanto, favorável à sustentabilidade do negócio a longo prazo:
o custo de perder a reputação por um vazamento seria infinitamente superior ao custo de manter um suporte rígido e uma infraestrutura sem deduplicação.
## 7.0 - Conclusão

O MEGA estabelece um padrão elevado de segurança ao remover o próprio provedor de serviços do círculo de confiança.
No entanto, essa arquitetura transfere a **responsabilidade total da custódia das chaves para o usuário**.
A análise indica que, embora o sistema seja tecnicamente resiliente contra ataques ao servidor, ele permanece vulnerável a ataques de engenharia social e à integridade da entrega do código cliente.
## 8.0 - Bibliografia

1. https://mega.nz/SecurityWhitepaper.pdf
2. https://mega.io/extensions
3. https://github.com/meganz
4. https://mega.io/security
5. https://mega-awry.io/