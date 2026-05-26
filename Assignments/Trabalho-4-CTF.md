<div class="image-pair" style="text-align: center; display: flex; margin: 0 0; gap: 60px;">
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
<h1 style="text-align: center">Capture The Flag: Dossiê Técnico</h1>
<p style="text-align: center"> Maykon Marcos Junior</p>
</div>

<div style="page-break-after: always;">
    <p style="text-align: center">Florianópolis<br>2026</p>
</div>
# **DOSSIÊ TÉCNICO**

Comprometimento de Infraestrutura de Validação Criptográfica 

## **Seção 1**

### **Metodologia e Vetor de Ataque**

Esta seção documenta de forma sequencial e reprodutível todo o fluxo da operação, desde a análise inicial do artefato \`secret.txt\` até a execução final bem-sucedida do verificador com a ordem forjada. 

#### **1.1 — Reconhecimento Inicial e Análise do Pacote** 

Após receber o pacote interceptado, procedeu-se ao inventário dos artefatos disponíveis e à verificação de sua integridade estrutural no sistema de arquivos.

![][image1]

**Terminal — Reconhecimento do pacote**

#### **1.2 — Criptoanálise do secret.txt (Cifra de César Estendida)** 

O arquivo secret.txt continha 64 caracteres ASCII distribuídos em duas linhas. A análise visual revelou padrões regulares indicativos de cifra de substituição monoalfabética. Realizou-se força bruta sobre os deslocamentos de Caesar no intervalo \[−10, \+10\], operando sobre todos os valores ordinais ASCII — e não apenas sobre o alfabeto A–Z — o que caracteriza uma variação estendida da cifra clássica. 

**Terminal — Criptoanálise da cifra de César** 

`Conteúdo bruto do secret.txt`

`![][image2]` 

`# Força bruta de deslocamento César (k = -10 a +10)` 

`![][image3]`

`Saida:`

`![][image4]`

A mensagem decifrada com deslocamento **k \= 4** revelou dois dados críticos: a existência de um arquivo de instruções (IUVA) e a senha de decriptação AES: **segredo**. 

#### **1.3 — Decriptação do Arquivo IUVA (AES-256-CBC)** 

Com a senha obtida, o arquivo binário IUVA foi decriptado usando o comando openssl enc com o esquema AES-256-CBC e derivação de chave PBKDF2, revelando um PDF com a documentação interna do verificador. 

**Terminal — Decriptação AES-256-CBC do arquivo IUVA**

**![][image5]**

O documento decriptado revelou o fluxo interno do verificador v2.2.0: quatro etapas de validação sequenciais envolvendo HMAC-SHA256, cadeia de confiança X.509, extração de chave pública e verificação de assinatura RSA. Crucialmente, o documento também expôs a chave usada no HMAC e que novos certificados CA podem ser adicionados diretamente à pasta .trust\_store/ sem qualquer autenticação adicional. 

#### **1.4 — Exploração da Falha Arquitetural: Forja de Identidade** 

A falha central reside no modelo de confiança aberto do verificador. Em vez de atacar a criptografia (o que seria computacionalmente inviável), a estratégia foi **criar uma CA própria e injetá-la no trust store**. A seguir estão os comandos executados sequencialmente. 

##### **Etapa A — Geração da CA Falsa** 
```python
import hmac, hashlib, subprocess

\# Mensagem forjada

forge\_path \= f"{pkg\_path}forge/"

os.**makedirs(forge\_path, exist\_ok\=True)**

ca\_sign\_forge \= f"{forge\_path}ca\_forjada.pem"

ca\_key\_forge \= f"{forge\_path}ca\_forjada.key"

\# Generate the CA private key

comando\_gen\_ca\_key \= f"""

openssl genrsa \-out {ca\_key\_forge} 2048

"""

**print(subprocess.run(comando\_gen\_ca\_key, shell\=True, stdout\=subprocess.PIPE, stderr\=subprocess.PIPE))**

**print(f"CA key at: {ca\_key\_forge}"**

\# Generate CA signature

comando\_cert\_sign \= f"""

openssl req \-new \-x509 \\

 \-key {ca\_key\_forge} \\

 \-out {ca\_sign\_forge} \\

 \-days 3650 \\

 \-subj "/CN=CA-Raiz-Falsa"

"""

**print(subprocess.run(comando\_cert\_sign, shell\=True, stdout\=subprocess.PIPE, stderr\=subprocess.PIPE))**

**print(f"CA signed at: {ca\_sign\_forge}")**

trust\_dir \= f"{pkg\_path}.trust\_store/"

os.**makedirs(f"{trust\_dir}", exist\_ok\=True)**

comando\_cp\_ca \= f"cp {ca\_sign\_forge} {trust\_dir}"

**print(subprocess.run(comando\_cp\_ca, shell\=True, stdout\=subprocess.PIPE, stderr\=subprocess.PIPE))**

**print(f"CA sign copied")**
```
###### **Saída:**
```shell
```
![][image6]

##### **Etapa B — Geração do Certificado de Operador Forjado** 

```python
ca\_sign\_forge \= f"{trust\_dir}ca\_forjada.pem"

op\_forge \= f"{forge\_path}operador\_forjado.key"

op\_sign\_forge \= f"{forge\_path}operador\_forjado.pem"

op\_csr\_forge \= f"{forge\_path}operador\_forjado.csr"

\# Generate Operator private key

comando\_gen\_op\_key \= f"""

openssl genrsa \-out {op\_forge} 2048

"""

**print(subprocess.run(comando\_gen\_op\_key, shell\=True, stdout\=subprocess.PIPE, stderr\=subprocess.PIPE))**

**print(f"Operator key at: {op\_forge}")**

\# Generate CSR

comando\_cert\_csr \= f"""

openssl req \-new \\

 \-key {op\_forge} \\

 \-out {op\_csr\_forge} \\

 \-subj "/CN=Operador"

"""

**print(subprocess.run(comando\_cert\_csr, shell\=True, stdout\=subprocess.PIPE, stderr\=subprocess.PIPE))**

**print(f"CSR at: {op\_csr\_forge}")**

\# Sign CSR with the CA signature

comando\_csr\_sign \= f"""

openssl req \-x509 \\

 \-in {op\_csr\_forge} \\

 \-CA {ca\_sign\_forge} \\

 \-CAkey {ca\_key\_forge} \\

 \-out {op\_sign\_forge} \\

 \-days 365

"""

\#   \-CAcreateserial \\

**print(subprocess.run(comando\_csr\_sign, shell\=True, stdout\=subprocess.PIPE, stderr\=subprocess.PIPE))**

**print(f"CSR signed at: {op\_sign\_forge}")**

\# Verify the chain

comando\_verify \= f"openssl verify \-CAfile {ca\_sign\_forge} {op\_sign\_forge}"

**print(subprocess.run(comando\_verify, shell\=True, stdout\=subprocess.PIPE, stderr\=subprocess.PIPE))**

**print(f"Chain verified")**
```

###### **Saída:**
---
```shell
```
![][image7]

##### **Etapa C — Geração da Mensagem, HMAC e Assinatura Digital** 
---
```python
msg\_forge \= f"{forge\_path}mensagem\_forjada.txt"

mac\_forge \= f"{forge\_path}hmac\_forjado.txt"

sign\_forge \= f"{forge\_path}assinatura\_forjada.bin"

\# Message

mensagem \= "Ordem Forjada: Acesso Total Concedido"

with **open(msg\_forge, "w")** as f:

   f.**write(mensagem)**

with **open(msg\_forge, "rb")** as f:

   mensagem \= f.**read()**

\# HMAC-SHA256

mac \= hmac.**new(b"1nt3gr1d4d3", mensagem, hashlib.sha256)**.**hexdigest()**

with **open(mac\_forge, "w")** as f:

   f.**write(mac)**

**print(f"\[+\] HMAC : {mac}")**

# Assinatura via openssl

comando\_sign \= f"""

openssl dgst \-sha256 \\

   \-sign {op\_forge} \\

   \-out {sign\_forge} \\

   {msg\_forge}

"""

print(subprocess.run(comando\_sign, shell\=True, stdout\=subprocess.PIPE, stderr\=subprocess.PIPE))

print(f"\[+\] Assinatura gerada: {sign\_forge}")
```
###### **Saída:**

![][image8]

##### **Etapa D — Teste da Mensagem Forjada**

![][image9]

## **Seção 02**
---
### **Mapeamento de Primitivas Criptográficas** 

Esta seção cataloga todas as tecnologias criptográficas identificadas na infraestrutura do grupo, descreve sua função arquitetural original e explica o método empregado para neutralizá-las ou contorná-las.

| P-01 | Cifra de César Estendida |
| ----- | :---- |
| Função Original  | Ofuscação da nota secret.txt, que continha a senha do arquivo IUVA e outras instruções operacionais. A variação 'estendida' aplicava o deslocamento sobre todo o espaço ASCII (0–255) em vez de apenas A–Z. |
| Método de Bypass | Força bruta trivial por ser um espaço de chave de tamanho 255, testado apenas de \-10 a 10 (foi um teste inicial, caso uma resposta não fosse encontrada uma faixa maior seria empregada) para obter a resposta. O deslocamento correto k=4 foi identificado pela legibilidade semântica da mensagem resultante em português. |
| Severidade  | **BAIXA — Segurança por obscuridade sem valor criptográfico real.** |

| P-02 | AES-256-CBC (OpenSSL \+ PBKDF2) |
| ----- | :---- |
| Função Original  | Proteção do conteúdo do arquivo IUVA (PDF com a documentação interna do verificador). Utilizava cifra de bloco AES com chave de 256 bits no modo Cipher Block Chaining (CBC), com derivação de chave via PBKDF2 para dificultar ataques de dicionário. |
| Método de Bypass | Não foi necessário quebrar a cifra. A senha ('segredo') foi obtida diretamente da mensagem decifrada no Passo 1 (P-01). Demonstra que a robustez da primitiva simétrica é irrelevante se o gerenciamento da chave for inadequado. |
| Severidade  | **ALTA (primitiva) — CRÍTICA (gestão de chave): segredo transmitido em canal inseguro.** |

| P-03 | HMAC-SHA256 |
| ----- | :---- |
| Função Original  | Verificação de integridade da mensagem na Etapa 1 do verificador. O HMAC-SHA256 garante que o conteúdo do arquivo não foi alterado após a emissão, combinando SHA-256 com uma chave secreta compartilhada para autenticar a origem. |
| Método de Bypass | A chave secreta HMAC (b'1nt3gr1d4d3') estava embutida em texto plano no código-fonte do verificador (snippet\_validacao.py extraído do IUVA). Com a chave em mãos, foi possível calcular um HMAC válido para qualquer mensagem arbitrária. |
| Severidade  | **CRÍTICA — Hardcoded secret invalida completamente a proteção.** |

| P-04 | Infraestrutura de Chaves Públicas X.509 (PKI) |
| ----- | :---- |
| Função Original  | Autenticação de identidade do emissor via certificados digitais X.509 nas Etapas 2 e 3\. O verificador percorria o diretório .trust\_store/ em busca de uma CA raiz capaz de validar o certificado do operador antes de aceitar qualquer ordem. |
| Método de Bypass | A falha arquitetural crítica: o trust store era um diretório comum no sistema de arquivos, sem proteção de escrita ou verificação de integridade. Criou-se uma CA auto-assinada própria e o arquivo .pem foi copiado para o diretório — operação que o próprio manual do verificador descreve como o mecanismo legítimo de atualização. A partir daí, qualquer certificado emitido pela CA forjada passou a ser aceito como legítimo. |
| Severidade  | **CRÍTICA — Trust store sem controle de acesso é o vetor principal.** |

| P-05             | RSA-2048 + SHA-256 (Assinatura Digital)                                                                                                                                                                                                                                           |
| ---------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Função Original  | Autenticação de autoria na Etapa 4. O verificador confirmava que a assinatura binária (.bin) correspondia à chave pública do certificado validado e ao hash SHA-256 do arquivo de mensagem, garantindo não-repúdio.                                                               |
| Método de Bypass | Não foi necessário atacar o RSA. Após comprometer a cadeia de confiança (P-04), gerou-se um par de chaves RSA-2048 próprio. A mensagem foi assinada com a chave privada do operador forjado, e o verificador — já confiando na CA injetada — aceitou a assinatura como autêntica. |
| Severidade       | **BAIXA (primitiva intacta) — Comprometida por cascata de falhas anteriores.**                                                                                                                                                                                                    |

## **Seção 03** 

### **Evidências de Comprometimento (IoC)** 

Esta seção apresenta os logs e saídas de terminal que comprovam a execução bem-sucedida de cada etapa da operação, culminando na aprovação da ordem forjada pelo verificador. 

**IoC-01 — Decriptação Bem-Sucedida da Cifra de César (k=4)** 

Saída da força bruta de deslocamento sobre o arquivo secret.txt, evidenciando o texto decifrado com k=4: 

`![][image4]`

A mensagem decifrada forneceu diretamente a senha AES (**segredo**) e confirmou a existência do arquivo IUVA como alvo da próxima etapa. 

**IoC-02 — Verificação da Cadeia de Confiança da CA Forjada** 

Confirmação de que o certificado do operador forjado é validado com sucesso pela CA falsa injetada no trust store:  
![][image7]

**IoC-03 — Cálculo do HMAC-SHA256 com Chave Extraída** 

O HMAC da mensagem forjada foi computado com sucesso usando a chave hardcoded extraída do snippet de código do verificador:![][image8]

**IoC-04 — Log Final do Verificador: Ordem Forjada Aceita como Legítima** Esta é a evidência definitiva do comprometimento total do sistema. O verificador executou todas as quatro etapas de validação e aprovou a ordem forjada, emitindo a flag de confirmação:  
![][image9]

**Resumo das Vulnerabilidades Exploradas**

| ID  | Vulnerabilidade  | CWE  | Impacto |
| :---- | ----- | :---- | ----- |
| `V-01`  | Chave HMAC embutida em código-fonte (hardcoded secret) | `CWE-321`  | Forja de MAC para qualquer mensagem |
| `V-02`  | Trust store sem controle de integridade ou acesso  | `CWE-295`  | Injeção de CA arbitrária; bypass da PKI |
| `V-03`  | Segredo AES transmitido em canal inseguro (cifra fraca) | `CWE-326`  | Exposição da chave de decriptação |
| `V-04`  | Ausência de verificação de integridade do verificador em si | `CWE-494`  | Código-fonte do verificador exposto no IUVA |

## **Seção 04** 

### **Conclusões e Recomendações** 

A operação demonstrou que a segurança de um sistema criptográfico é tão forte quanto seu elo mais fraco. Embora o grupo empregasse primitivas modernas e robustas (AES-256, RSA-2048, SHA-256), a arquitetura como um todo foi comprometida em sua totalidade por falhas de design e de gestão — sem que nenhuma primitiva criptográfica fosse de fato quebrada. 

### **Recomendações para Hardening**

1. **Remover chave HMAC do código-fonte.**   
   1. Utilizar variáveis de ambiente, HSM (Hardware Security Module) ou serviço de gestão de segredos (ex: HashiCorp Vault). Jamais embutir segredos em texto plano.  
2. **Proteger o trust store com controle de integridade.**   
   1. Implementar hash criptográfico do diretório .trust\_store/ verificado na inicialização, permissões de sistema de arquivos restritas (root-only) e, idealmente, assinatura do catálogo de CAs.  
3. **Substituir a cifra de César por canal seguro.**   
   1. Utilizar TLS/mTLS para transmissão de credenciais operacionais. Cifras clássicas não oferecem segurança mensurável.  
4. **Não distribuir lógica interna do verificador.**   
   5. O arquivo IUVA expôs o algoritmo completo e a chave HMAC. Separar configurações de runtime do executável e usar offuscação ou TEE.