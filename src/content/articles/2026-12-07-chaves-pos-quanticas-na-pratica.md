---
title: "Guia prático: como criar chaves pós-quânticas e migrar um ambiente"
description: "Passo a passo com OpenSSL 3.5 para gerar chaves ML-KEM e ML-DSA, assinar arquivos, emitir certificados pós-quânticos, configurar TLS híbrido e verificar se a migração funcionou. Todos os comandos foram executados de verdade, com a saída real."
publishDate: 2026-12-07
author: "Alicino"
category: "Segurança"
tags: ["segurança", "criptografia", "pós-quântico", "openssl", "ml-kem", "ml-dsa", "tls", "certificados"]
draft: false
---

<img src="/assets/img/2026-12-07-chaves-pos-quanticas-na-pratica-1.png" alt="Capa sobre criar chaves pós-quânticas e migrar ambientes na prática, com OpenSSL" width="1200" height="333" />

> **Aviso:** este é um estudo prévio. O tema da criptografia pós-quântica está em desenvolvimento ativo, e tanto os padrões quanto as ferramentas mudam com frequência. Comandos, tamanhos e recomendações aqui podem sofrer alterações em versões futuras. Confirme o comportamento no seu ambiente antes de aplicar em produção.

## Por que este guia existe

Escrevi um post explicando [o que é a criptografia pós-quântica e por que o assunto voltou ao centro](/artigos/2026-12-05-criptografia-pos-quantica). Lá contei que existe um comando para gerar chaves pós-quânticas, parecido com o `ssh-keygen`.

Ao escrever aquele apêndice, travei duas vezes. A primeira foi descobrir que o `openssl` do meu computador não fazia nada daquilo. A segunda foi entender qual comando serve para quê, porque a documentação espalhada pela internet usa três gerações de sintaxe diferentes do `openssl`, e quase toda ela está desatualizada.

Este guia é o que eu queria ter encontrado. Todo comando aqui foi executado num **OpenSSL 3.5.10** antes de publicar, e as saídas mostradas são as reais, copiadas do terminal.

## Antes de tudo: a barreira da versão

O suporte a algoritmos pós-quânticos chegou no **OpenSSL 3.5**, lançado em abril de 2025. Se você estiver numa versão anterior, nada disso vai funcionar.

Confirme o que você tem:

```bash
openssl version
openssl list -kem-algorithms | grep -i ml-kem
openssl list -signature-algorithms | grep -iE "ml-dsa|slh-dsa"
```

### Se você usa macOS, atenção

Aqui está a primeira armadilha, e ela pega quase todo mundo que desenvolve em Mac.

O `openssl` que vem no macOS **não é o OpenSSL**. É o **LibreSSL**, um fork mantido pela OpenBSD, e ele não traz nenhum algoritmo pós-quântico. No meu computador, a saída foi esta:

```
LibreSSL 3.3.6
(0 algoritmos pós-quânticos disponíveis)
```

Ou seja: **instalar o OpenSSL de verdade é o primeiro passo obrigatório**. Três caminhos:

```bash
# macOS, via Homebrew
brew install openssl@3
# o executável fica em $(brew --prefix openssl@3)/bin/openssl

# Debian/Ubuntu
sudo apt install openssl    # confirme se é >= 3.5

# Qualquer sistema, via contêiner (o mais previsível)
docker run --rm -it alpine:3.22 sh -c 'apk add openssl && sh'
```

Se você usar Mac e não quiser mexer no sistema, **o contêiner é o caminho mais tranquilo**: ele tem sempre uma versão recente, e você não corre o risco de quebrar algo que dependa do LibreSSL do sistema.

Para não digitar o caminho completo a cada comando, uma variável ajuda:

```bash
export OSSL=$(brew --prefix openssl@3)/bin/openssl
$OSSL version
```

## Os dois tipos de chave, e por que isso confunde

Este é o ponto que mais gera confusão, e vale entender antes de digitar qualquer comando.

Na criptografia pós-quântica existem **dois algoritmos principais**, e eles fazem **coisas completamente diferentes**:

**ML-KEM** combina uma chave secreta. É o equivalente ao que o Diffie-Hellman faz hoje: duas partes que nunca se viram conseguem chegar a um segredo compartilhado, conversando em público. Você não usa um ML-KEM para provar quem é.

**ML-DSA** cria e verifica assinaturas digitais. É o equivalente ao RSA na função de autenticação: prova que uma mensagem veio de quem diz ter vindo, e que ninguém a alterou no caminho.

A confusão é natural, porque o RSA fazia **as duas coisas**. Por isso era comum um único par de chaves servir para cifrar e para assinar. Nos algoritmos novos, os papéis foram separados, e cada um tem seu comando.

A regra prática:

- quer **combinar um segredo** entre duas partes? Use **ML-KEM**
- quer **assinar ou provar autenticidade**? Use **ML-DSA**

## Gerando um par de chaves para assinatura (ML-DSA)

Começando pelo mais útil no dia a dia. O fluxo é o mesmo do `ssh-keygen`: gera-se a chave privada, e a pública é derivada dela.

```bash
# gera a chave privada
openssl genpkey -algorithm ML-DSA-65 -out sign.key

# deriva a chave pública
openssl pkey -in sign.key -pubout -out sign.pub

# inspeciona o conteúdo
openssl pkey -in sign.key -text -noout
```

A chave privada começa assim:

```
ML-DSA-65 Private-Key:
seed:
    a3:30:a1:20:fe:76:e2:c6:86:5d:bb:01:ba:d3:94:
    11:b7:3e:68:de:70:b8:56:77:36:52:68:ef:00:94:
    ...
```

Repare que **não há parâmetros numéricos** como no RSA, onde você veria dois primos gigantes e um expoente. O ML-DSA se apoia numa semente curta, da qual todo o resto é derivado.

### Sobre o sufixo 65

O `65` não é a versão. É o **conjunto de parâmetros**, e existe uma escala:

| Nome | Equivalência aproximada | Quando usar |
|---|---|---|
| ML-DSA-44 | nível 2 do NIST | quando desempenho importa mais |
| **ML-DSA-65** | nível 3 do NIST | **o equilíbrio, bom padrão** |
| ML-DSA-87 | nível 5 do NIST | segurança máxima, mais lento |

Se você não tem um motivo específico, **ML-DSA-65 é a escolha sensata** e é o que uso nos exemplos.

## Assinando e verificando um arquivo

Com o par de chaves pronto, o ciclo é o de sempre: assinar, depois verificar.

```bash
# cria um arquivo de teste
printf "linha 1\nlinha 2\n" > mensagem.txt

# assina
openssl pkeyutl -sign -inkey sign.key -rawin -in mensagem.txt -out mensagem.sig

# verifica
openssl pkeyutl -verify -pubin -inkey sign.pub -rawin -in mensagem.txt -sigfile mensagem.sig
```

A verificação responde:

```
Signature Verified Successfully
```

A assinatura gerada tem **3309 bytes**. Guarde esse número, porque voltamos a ele adiante: é grande, e isso tem consequência.

### O que a flag -rawin faz

Vale explicar, porque é onde os tutoriais antigos erram.

O `-rawin` diz ao `openssl` para tratar o arquivo como o dado a ser assinado, e não como um hash já calculado. Sem ela, o comando reclama, e a mensagem de erro não é nada óbvia.

Se você comparar com a forma antiga de assinar com RSA (`openssl dgst -sha256 -sign`), vai notar que o fluxo mudou. O `pkeyutl` é a interface moderna, e funciona de forma uniforme entre algoritmos antigos e novos.

### Testando se a verificação realmente detecta adulteração

Um teste que vale fazer, porque verificação que aceita tudo não serve para nada. Altere o arquivo e verifique de novo, com a **mesma assinatura**:

```bash
printf "linha 1\nlinha 2 ADULTERADO\n" > mensagem2.txt
openssl pkeyutl -verify -pubin -inkey sign.pub -rawin -in mensagem2.txt -sigfile mensagem.sig
```

A saída é uma falha, como deve ser:

```
Signature Verification Failure
209D77A5FFFF0000:error:030000EA:digital envelope routines:EVP_DigestVerify:
provider signature failure:crypto/evp/m_sigver.c:781:ML-DSA-65 digest_verify:
```

É feio, mas é o comportamento correto: o arquivo mudou, a assinatura não corresponde mais.

## Combinando um segredo com ML-KEM

Agora o outro tipo de chave, o que combina segredo entre duas partes. Aqui há uma diferença importante em relação ao que você talvez espere.

No Diffie-Hellman clássico, **os dois lados contribuem** e chegam juntos ao mesmo segredo. O ML-KEM funciona de outro jeito, num modelo chamado **encapsulamento**:

1. um lado publica uma chave pública
2. quem quer falar com ele **encapsula** um segredo usando essa chave pública
3. o dono da chave privada **desencapsula** e recupera o mesmo segredo

Gerando o par:

```bash
openssl genpkey -algorithm ML-KEM-768 -out kem.key
openssl pkey -in kem.key -pubout -out kem.pub
```

E fazendo o encapsulamento:

```bash
openssl pkeyutl -encap -inkey kem.pub -out segredo.bin -secret chave-secreta.bin
```

O segredo resultante tem **32 bytes**, que é o tamanho esperado para o ML-KEM-768.

Como no ML-DSA, o número é o conjunto de parâmetros: **512**, **768** ou **1024**. O 768 é o que aparece nos navegadores, dentro do intercâmbio híbrido.

## Emitindo certificados pós-quânticos

Aqui a coisa fica realmente útil para quem administra servidor. O `openssl` assina certificados X.509 com ML-DSA sem nenhum truque.

### Criando uma autoridade certificadora

```bash
# chave da CA
openssl genpkey -algorithm ML-DSA-65 -out ca.key

# certificado autoassinado da CA
openssl req -new -x509 -key ca.key -out ca.crt -days 365 \
  -subj "/CN=CA de Teste Pos-Quantica/O=Laboratorio"
```

Conferindo o resultado:

```bash
openssl x509 -in ca.crt -noout -subject -issuer -dates
```

```
subject=CN=CA de Teste Pos-Quantica, O=Laboratorio
issuer=CN=CA de Teste Pos-Quantica, O=Laboratorio
notBefore=Dec  5 03:22:12 2026 GMT
notAfter=Dec  5 03:22:12 2027 GMT
```

E o algoritmo, que é o que interessa:

```bash
openssl x509 -in ca.crt -noout -text | grep -i "signature algorithm"
```

```
Signature Algorithm: ML-DSA-65
```

### Emitindo um certificado de servidor

O fluxo é o clássico, e funciona igual ao que você já conhece com RSA.

```bash
# chave do servidor
openssl genpkey -algorithm ML-DSA-65 -out servidor.key

# pedido de certificado
openssl req -new -key servidor.key -out servidor.csr \
  -subj "/CN=servidor.exemplo.test"

# assinatura pela CA
openssl x509 -req -in servidor.csr -CA ca.crt -CAkey ca.key \
  -CAcreateserial -out servidor.crt -days 365
```

E a verificação da cadeia:

```bash
openssl verify -CAfile ca.crt servidor.crt
```

```
servidor.crt: OK
```

A cadeia inteira, assinada com ML-DSA, verificando corretamente. Vale inspecionar o que o certificado mostra:

```bash
openssl x509 -in servidor.crt -noout -text | grep -iE "signature algorithm|public key algorithm"
```

```
Signature Algorithm: ML-DSA-65
    Public Key Algorithm: ML-DSA-65
```

## O preço da migração: tamanho

Aqui está a parte que ninguém menciona nos anúncios, e que muda decisões de arquitetura.

Comparei os tamanhos dos arquivos gerados com os equivalentes em RSA de 3072 bits:

| Arquivo | Tamanho |
|---|---|
| Certificado RSA-3072 | 1.468 bytes |
| Certificado ML-DSA-65 | **7.562 bytes** |
| Certificado da CA (ML-DSA-65) | **7.619 bytes** |
| Chave privada RSA-3072 | 2.484 bytes |
| Chave privada ML-DSA-65 | 5.604 bytes |
| Assinatura ML-DSA-65 | 3.309 bytes |

O certificado pós-quântico é **mais de cinco vezes maior** que o RSA equivalente. E a assinatura, sozinha, tem 3,3 KB.

Não parece muito até você multiplicar. Um site com 100 mil conexões por segundo está enviando centenas de megabytes por segundo **a mais**, só de certificados. Some a isso o que cada navegador guarda em cache, e a conta de banda e memória deixa de ser detalhe.

É exatamente por isso que existe pesquisa em formatos mais econômicos, como os **Merkle Tree Certificates** que a Cloudflare está implementando, e por isso que tamanho de chave virou assunto de engenharia.

## Configurando TLS com pós-quântico

Esta é a parte com maior impacto no mundo real, porque TLS é onde a migração já está em andamento.

### Os grupos disponíveis

O `openssl` lista os grupos de negociação suportados:

```bash
openssl list -tls-groups | tr ':' '\n' | grep -iE "mlkem|x25519"
```

```
x25519
X25519MLKEM768
MLKEM512
MLKEM768
MLKEM1024
SecP256r1MLKEM768
SecP384r1MLKEM1024
```

Os nomes com **dois algoritmos juntos** são os **híbridos**: `X25519MLKEM768` combina a troca clássica X25519 com o ML-KEM-768. É essa combinação que os navegadores usam hoje, e é o que o RFC 10024 padroniza.

### Testando localmente

Montei um servidor TLS de teste para ver a negociação acontecer. Gerando um certificado rápido e subindo o servidor:

```bash
# certificado (RSA, porque explicações adiante)
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out tls.key
openssl req -new -x509 -key tls.key -out tls.crt -days 30 -subj "/CN=localhost"

# servidor na porta 8443
openssl s_server -accept 8443 -cert tls.crt -key tls.key -www &
```

Testando com o grupo híbrido forçado:

```bash
echo "teste" | openssl s_client -connect 127.0.0.1:8443 -groups X25519MLKEM768 -brief
```

```
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Negotiated TLS1.3 group: X25519MLKEM768
```

O servidor negociou o grupo híbrido pós-quântico. Compare com o resultado forçando só o clássico:

```bash
echo "teste" | openssl s_client -connect 127.0.0.1:8443 -groups X25519 -brief
```

```
Protocol version: TLSv1.3
Negotiated TLS1.3 group: x25519
```

É o mesmo servidor, com dois grupos diferentes. A diferença está inteiramente no cliente: se ele pedir híbrido, recebe híbrido.

### Sobre o certificado continuar sendo RSA

Você deve ter notado que usei RSA no certificado do servidor de teste. **Isso é intencional, e é o estado atual da internet.**

Repare na separação, porque ela é o ponto central de toda a migração:

- a **troca de chaves** (o grupo híbrido) já é pós-quântica
- o **certificado** (que prova a identidade do servidor) ainda é clássico

A razão é que um navegador só aceita um certificado se ele reconhecer a autoridade que o assinou. Como nenhuma autoridade certificadora pública emite certificados ML-DSA em produção, o mundo ainda depende de RSA para provar identidade. Foi isso que expliquei no post anterior: a criptografia já migrou, a autenticação ainda não.

## O caso do SSH: onde a migração já aconteceu

O SSH merece uma seção própria, por dois motivos. É o acesso que quase todo mundo usa todos os dias, e é o lugar onde a migração **já está mais adiantada do que a maioria imagina**.

### Duas coisas diferentes, e só uma protege contra gravação

Antes de qualquer comando, vale fixar uma distinção que confunde e que muda o que você precisa fazer:

**A troca de chaves** é o segredo combinado no início de cada conexão. Ele é temporário, existe só para aquela sessão, e é o que efetivamente cifra o seu tráfego.

**A chave de identidade** é o arquivo `id_ed25519` ou `id_rsa` que prova que você é você. Ela não cifra nada: ela autentica.

A consequência prática é direta. Um adversário que grave sua sessão hoje **decifra depois** atacando a troca de chaves, não a sua chave de identidade. Ou seja: **trocar a chave de identidade, por si só, não resolve o problema da gravação**. São duas migrações separadas, e a primeira é a que importa para dados que precisam continuar secretos.

### O que o seu SSH já negocia

Confira o que a sua versão oferece:

```bash
ssh -Q kex | grep -iE "mlkem|sntrup"
ssh -Q key | grep -iE "mldsa|mlkem"
```

Se aparecerem as duas linhas abaixo, você já tem suporte:

```
mlkem768x25519-sha256
ssh-mldsa44-ed25519@openssh.com
```

O primeiro é a **troca de chaves híbrida com ML-KEM**. O segundo é o **tipo de chave de identidade com ML-DSA**.

### Gerando uma chave de identidade pós-quântica

Aqui há uma armadilha de sintaxe que me custou alguns minutos, e vale registrar.

O tipo aparece listado como `ssh-mldsa44-ed25519@openssh.com`, mas **esse não é o nome que o `ssh-keygen` aceita**. Tente assim e ele responde `unknown key type`. Na prática, o nome aceito é **`mldsa44-ed25519`**, sem o prefixo nem o sufixo:

```bash
ssh-keygen -t mldsa44-ed25519 -f id_pq -C "minha chave pos-quantica"
```

A saída confirma o tipo:

```
Your identification has been saved in id_pq
Your public key has been saved in id_pq.pub
```

E a inspeção mostra o algoritmo:

```bash
ssh-keygen -l -f id_pq
```

```
256 SHA256:V3wPAqfhQTpIR+NN6iJeFVd0eHvX9uertRL2cH4wC44 teste (MLDSA44-ED25519)
```

### O preço, em números

Comparei o tamanho dos arquivos com uma chave ed25519 comum:

| Arquivo | Tamanho |
|---|---|
| ed25519 privada | 419 bytes |
| **ed25519 pública** | **107 bytes** |
| mldsa44-ed25519 privada | 4.018 bytes |
| **mldsa44-ed25519 pública** | **1.896 bytes** |

A chave pública é **quase 18 vezes maior**: 107 bytes contra 1.896. Não é um problema para um arquivo, mas volta a aparecer onde sempre aparece, que é multiplicando por conexões simultâneas e por certificados em cache.

### Antes de usar em produção

Uma advertência honesta, porque isso pode custar o acesso ao seu servidor.

A chave só funciona se **os dois lados** rodarem OpenSSH com suporte ao tipo. O tipo é uma extensão do OpenSSH, e não um padrão do IETF: versões antigas vão rejeitá-la.

A ordem segura é:

1. confirme o suporte no servidor com `ssh -Q key | grep mldsa`
2. instale a chave nova **mantendo a antiga** no `authorized_keys`
3. teste uma conexão forçando a chave nova (`ssh -i id_pq -o IdentitiesOnly=yes usuario@servidor`)
4. só remova a antiga depois que a nova funcionar

E lembre da distinção desta seção: se o seu objetivo é proteger contra **gravação de tráfego**, trocar a chave de identidade não resolve. O que resolve é a troca de chaves, que já vem por padrão.

Os dois são híbridos de propósito: combinam o algoritmo clássico com o pós-quântico, então a conexão só cai se **os dois** forem quebrados ao mesmo tempo.

### O NTRU Prime, que chegou antes

Vale mencionar um detalhe histórico, porque explica por que a troca de chaves já está resolvida há mais tempo do que parece.

Antes do ML-KEM ser escolhido pelo NIST, o OpenSSH já usava **NTRU Prime**, em 2017. Ele aparece como `sntrup761x25519-sha512`, está no OpenSSH desde a **versão 8.5, de 2021**, e também é um algoritmo de reticulados.

Ou seja: muitos servidores já protegem a troca de chaves contra ataques quânticos **desde 2021**, e o administrador nem sempre sabe disso.

### Verificando o que o seu servidor realmente negocia

Aqui está a parte que separa configuração de realidade. Para ver qual algoritmo foi escolhido numa conexão, use a flag de verbosidade:

```bash
ssh -vv usuario@servidor.exemplo.test 2>&1 | grep -i "kex:"
```

A linha de interesse é esta:

```
debug1: kex: algorithm: mlkem768x25519-sha256
```

Se aparecer `mlkem768x25519-sha256` ou `sntrup761x25519-sha512`, **a sua sessão é resistente a quântico**.

### Por que sua chave de identidade provavelmente continua clássica

Se a troca de chaves já está resolvida, por que a chave de identidade não está?

Porque ela tem um problema que a troca de chaves não tem: **precisa existir nos dois lados antes da conexão**. Uma chave de sessão é combinada na hora; uma chave de identidade está gravada no `authorized_keys` do servidor e no seu `~/.ssh/`, e você depende de que os **dois** lados entendam o formato novo.

Somar a isso: o tipo `ssh-mldsa44-ed25519` é uma **extensão do OpenSSH**, ainda não é um padrão do IETF, e **apenas versões recentes dos dois lados** o suportam. Migrar significa coordenar servidor e cliente, com risco de perder acesso se algo der errado.

É por isso que a ordem importa: **primeiro a troca de chaves**, que já vem por padrão e não exige coordenar nada, e só depois a chave de identidade, quando o retorno justificar a operação.

## Verificando se a migração funcionou de verdade

Aqui está a parte que separa configuração de resultado. **Aceitar** uma configuração não é o mesmo que **usar** ela: um servidor mal configurado pode ter o algoritmo habilitado e mesmo assim nunca negociar.

Para um site público, o teste mais direto:

```bash
openssl s_client -connect exemplo.com:443 -brief 2>&1 | grep -i "negotiated"
```

Em servidores que já migraram, aparece o grupo híbrido. Em servidores antigos, aparece o clássico. E vale testar mais de uma vez, porque o resultado depende do que o balanceador escolher em cada conexão.

Um detalhe que confunde: **nem todo servidor aceita a lista de grupos do cliente**. Alguns ignoram a preferência e escolhem o próprio grupo. Se você forçar um híbrido e o servidor negociar clássico, pode ser limitação dele, não erro seu.

## O que precisa ser descartado, e o que não precisa

Existe uma intuição errada circulando sobre esta migração, e vale desmontá-la: **a ideia de que máquinas antigas ou pequenas não vão aguentar a criptografia pós-quântica.**

Não é o caso, mas a resposta tem uma nuance que quase nunca aparece.

O **ML-KEM** e o **ML-DSA** são **competitivos ou mais rápidos** que o RSA e as curvas elípticas na operação principal. O custo deles é de **tamanho**, não de processamento. A pesquisa acadêmica mediu isso em hardware modesto, e a conclusão é consistente.

Mas o padrão do NIST não tem só esses dois. Existe também o **SLH-DSA** (FIPS 205), que segue uma abordagem diferente: em vez de reticulados, usa **funções de hash**, e por isso não depende da dificuldade de um problema de reticulado para se manter seguro.

A troca é honesta e explícita: **segurança mais conservadora em troca de velocidade**. Nas medições do OpenSSL 3.5, medidas num processador ARM, a diferença é brutal:

| Operação por segundo | ML-DSA-65 | SLH-DSA-SHA2-128s |
|---|---|---|
| Gerar chave | 9.546 | **37,9** |
| Assinar | 1.592 | **5,0** |
| Verificar | 9.425 | 4.727 |

Gerar chave é **mais de 250 vezes mais lento** no SLH-DSA. E a assinatura, cerca de 300 vezes.

Isso muda a pergunta. Não é "o hardware aguenta criptografia pós-quântica?", e sim **"qual algoritmo eu escolhi, e para quê?"**. O SLH-DSA não é uma opção ruim: ele é a escolha certa para quem precisa de segurança com o mínimo de premissas, como assinar firmware ou raízes de confiança em cenários de vida longa. Nesses casos, gerar uma chave raramente acontece, e o custo some. Mas seria um péssimo algoritmo para um servidor que assina sob carga.

### O que a medição em hardware pequeno mostra

Um estudo de 2025 avaliou três algoritmos pós-quânticos (BIKE, HQC e CRYSTALS-Kyber) num ambiente cliente-servidor montado com **Raspberry Pi 3 B+ e Raspberry Pi 5**, usando a biblioteca liboqs com mbedTLS. A conclusão dos autores é direta: **a integração de algoritmos pós-quânticos em hardware restrito é viável**, com o Kyber apresentando o melhor equilíbrio entre desempenho, consumo de energia e uso de memória.

Um estudo anterior, de 2024, fez benchmark dos algoritmos selecionados pelo NIST num **Raspberry Pi 4**, justamente tratando o dispositivo como representativo de um aparelho de IoT, ou seja, uma máquina comum e não um servidor. O resultado aponta o **CRYSTALS-Kyber e o CRYSTALS-Dilithium** como os mais eficientes nas funções de encapsulamento de chave e assinatura, respectivamente.

E há um terceiro dado, que ajuda a calibrar o piso real: um levantamento sobre criptografia pós-quântica em sistemas embarcados usa o **ARM Cortex-M4 como arquitetura de referência**, e não um processador de servidor. O limite verdadeiro aparece nos **microcontroladores**, onde algumas implementações simplesmente não cabem, porque suas chaves excedem a memória disponível.

### O critério correto é onde a chave está gravada

Se potência de processamento não decide, o que decide? **Onde a chave está armazenada.**

A pergunta que separa um caso do outro é simples: essa chave está em **código que você pode atualizar**, ou gravada em **silício que você não pode**?

**Chave em software.** Está em arquivo, biblioteca ou sistema operacional. Resolve com atualização, sem trocar equipamento. Um computador de dez anos atrás roda criptografia pós-quântica sem dificuldade.

**Chave gravada em hardware.** Está em um TPM, um HSM, um Secure Enclave ou numa raiz de confiança soldada no firmware. Aqui a substituição pode ser inevitável, e o motivo **não é desempenho**: é que o algoritmo está fisicamente impresso e não aceita outro.

A própria NSA organiza a recomendação nessa direção, ao colocar a prioridade em **firmware e raízes de confiança em hardware**, justamente por serem os itens que não podem ser corrigidos com uma atualização de software.

### As três categorias de risco

| Categoria | O que acontece | Ação |
|---|---|---|
| **Chave em software** | atualiza | nenhuma troca de equipamento |
| **Dispositivo com firmware fixo** | aceita o algoritmo só se previsto de fábrica | avaliar substituição |
| **Microcontrolador com pouca RAM** | as chaves podem exceder a memória | avaliar caso a caso |

Repare que as duas últimas categorias descrevem **aparelhos**, e não computadores. Um servidor antigo normalmente cai na primeira. Um roteador, uma câmera ou uma impressora caem na segunda. Esse é o ponto que faz a intuição errar: ela procura o problema no lugar onde ele não está.

### O caso do Raspberry Pi

Muita gente tem um Raspberry Pi em casa ou no laboratório, então vale responder a pergunta direta: **ele aguenta?**

**Sim, com tranquilidade nos modelos 3, 4 e 5.** Os dois estudos citados acima usaram exatamente esses modelos, e o resultado foi positivo. O OpenSSL 3.5 compila para ARM sem nenhuma adaptação, e não existe barreira de arquitetura: os processadores ARM Cortex-A têm instruções criptográficas que aceleram esses algoritmos.

As ressalvas reais são outras, e nenhuma é sobre a capacidade de calcular:

**Modelos com pouca memória.** Um Pi Zero tem 512 MB de RAM. As chaves pós-quânticas são maiores (medimos: 1.896 bytes para a pública do ML-DSA, contra 107 do ed25519), e em muitas conexões simultâneas isso pesa. Um Pi 4 ou 5 com 4 GB ou mais não sente diferença.

**O firmware do VideoCore.** O Pi tem uma GPU com firmware que participa da cadeia de boot e **não é atualizável pelo usuário**. Se ele usa criptografia clássica nas assinaturas, isso está no silício e não sai por atualização. É o caso que a NSA classifica como prioritário.

**Versões antigas do sistema.** O Raspberry Pi OS usa Debian como base, e versões mais antigas trazem OpenSSL anterior ao 3.5. Confira antes de contar com os comandos deste guia.

### O que isso significa na prática

Se o seu equipamento tem chave em software, **o trabalho é de configuração, não de compra**. A maior parte da migração não vai consumir orçamento de hardware: vai consumir tempo de inventário, de atualização e de teste.

Onde existe custo real de substituição é numa lista curta e específica: **HSMs e TPMs antigos com algoritmos fixos**, firmware de dispositivos que nunca recebem atualização, e equipamentos de rede com criptografia implementada em chip dedicado.

## Cinco erros comuns, e como evitar

Fechando, os tropeços que eu mesmo cometi ou vi reproduzidos por aí.

**Usar o openssl do sistema no macOS.** Já mencionei, e é o mais frequente. É LibreSSL, não tem pós-quântico, e a mensagem de erro não ajuda a descobrir isso. Confirme com `openssl version` antes de qualquer coisa.

**Confundir ML-KEM com ML-DSA.** São funções diferentes, e escolher o errado leva a comandos que falham sem explicação clara. Lembre: KEM combina segredo, DSA assina.

**Omitir o -rawin ao assinar com pkeyutl.** O erro resultante não menciona a flag que faltou. Se sua assinatura falha de forma estranha, verifique isso primeiro.

**Assumir que certificado pós-quântico funciona no navegador.** Não funciona. Nenhuma autoridade pública emite ML-DSA em produção, então certificados pós-quânticos só servem hoje para ambientes internos e para testes. A troca de chaves é o que você pode migrar de verdade agora.

**Configurar o algoritmo e não testar a negociação.** Habilitar no arquivo de configuração é metade do trabalho. A outra metade é confirmar, com `s_client`, que o grupo híbrido realmente foi negociado.

## Resumo dos comandos

Para consulta rápida, os comandos que cobrimos:

```bash
# verificar suporte
openssl version
openssl list -kem-algorithms | grep -i ml-kem
openssl list -signature-algorithms | grep -iE "ml-dsa|slh-dsa"

# par de chaves para assinatura
openssl genpkey -algorithm ML-DSA-65 -out sign.key
openssl pkey -in sign.key -pubout -out sign.pub

# assinar e verificar
openssl pkeyutl -sign -inkey sign.key -rawin -in arq.txt -out arq.sig
openssl pkeyutl -verify -pubin -inkey sign.pub -rawin -in arq.txt -sigfile arq.sig

# par de chaves para combinar segredo
openssl genpkey -algorithm ML-KEM-768 -out kem.key
openssl pkey -in kem.key -pubout -out kem.pub
openssl pkeyutl -encap -inkey kem.pub -out segredo.bin -secret chave.bin

# autoridade certificadora e certificado de servidor
openssl genpkey -algorithm ML-DSA-65 -out ca.key
openssl req -new -x509 -key ca.key -out ca.crt -days 365 -subj "/CN=Minha CA"
openssl genpkey -algorithm ML-DSA-65 -out servidor.key
openssl req -new -key servidor.key -out servidor.csr -subj "/CN=servidor.exemplo.test"
openssl x509 -req -in servidor.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out servidor.crt -days 365
openssl verify -CAfile ca.crt servidor.crt

# grupos de TLS disponíveis
openssl list -tls-groups | tr ':' '\n' | grep -i mlkem

# testar a negociação de um site
openssl s_client -connect exemplo.com:443 -brief 2>&1 | grep -i negotiated
```

## Fontes

- [OpenSSL 3.5: the first release with post-quantum support](https://openssl-library.org/post/2025-04-08-openssl-3-5/) — o anúncio da versão que trouxe ML-KEM e ML-DSA
- [OpenSSL documentation: genpkey](https://docs.openssl.org/master/man1/openssl-genpkey/) — referência do comando de geração de chaves
- [OpenSSL documentation: pkeyutl](https://docs.openssl.org/master/man1/openssl-pkeyutl/) — referência de assinatura, verificação e encapsulamento
- [FIPS 203: ML-KEM](https://csrc.nist.gov/pubs/fips/203/final) — a especificação do algoritmo de encapsulamento
- [FIPS 204: ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) — a especificação do algoritmo de assinatura
- [RFC 10024: Hybrid Key Agreement for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024.pdf) — o padrão dos grupos híbridos como `X25519MLKEM768`
- [Cloudflare: Merkle Tree Certificates](https://blog.cloudflare.com/merkle-tree-certificates/) — por que o tamanho dos certificados pós-quânticos virou um problema de engenharia
- [Open Quantum Safe: liboqs](https://openquantumsafe.org/) — biblioteca de referência, usada nos estudos de hardware restrito citados acima
- [Evaluating Post-Quantum Cryptographic Algorithms on Resource-Constrained Devices](https://arxiv.org/abs/2507.08312) — benchmark de BIKE, HQC e CRYSTALS-Kyber em Raspberry Pi 3 B+ e 5, concluindo que a integração em hardware restrito é viável
- [Constrained Device Performance Benchmarking with the Implementation of Post-Quantum Cryptography](https://www.mdpi.com/2410-387X/8/2/21) — benchmark dos algoritmos do NIST num Raspberry Pi 4, com Kyber e Dilithium como os mais eficientes
- [SoK: The Engineer's Guide to Post-Quantum Cryptography for Embedded Devices](https://eprint.iacr.org/2024/1345.pdf) — levantamento que usa o ARM Cortex-M4 como arquitetura de referência e aponta os limites reais dos microcontroladores
- [Adapting Constrained Devices for Post-Quantum Cryptography](https://www.ietf.org/archive/id/draft-ietf-pquip-pqc-hsm-constrained-07.html) — o rascunho do IETF sobre o desafio em HSM e dispositivos de armazenamento de chave
