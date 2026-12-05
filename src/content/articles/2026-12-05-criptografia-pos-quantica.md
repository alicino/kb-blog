---
title: "O que é a criptografia pós-quântica e por que se fala tanto nela agora"
description: "Em dezembro de 2026 a NSA pediu transição imediata, nove gigantes de tecnologia assinaram um documento conjunto e a Cloudflare antecipou sua meta em dois anos. Entenda o que é criptografia pós-quântica, por que o RSA e as curvas elípticas estão no centro disso, o que o computador quântico tem a ver, o que a IA mudou e o que fazer hoje no seu ambiente."
publishDate: 2026-12-05
author: "Alicino"
category: "Segurança"
tags: ["segurança", "criptografia", "pós-quântico", "quântico", "rsa", "ml-kem", "privacidade"]
draft: false
---

<img src="/assets/img/2026-12-05-criptografia-pos-quantica-1.png" alt="Capa sobre o que é a criptografia pós-quântica e por que o tema voltou ao centro das discussões" width="1200" height="333" />

## Três dias que colocaram o assunto no centro da conversa

No começo de dezembro de 2026, três coisas aconteceram em sequência, e juntas explicam por que o tema voltou.

No dia **30 de novembro**, a Anthropic publicou quatro artigos de matemática sobre **criptografia de reticulados** (lattice), a base da criptografia pós-quântica. Junto veio uma formalização em Lean, uma linguagem usada para provar teoremas com assistência de computador.

No dia **2 de dezembro**, a **NSA** publicou um aviso pedindo transição imediata para criptografia pós-quântica. No mesmo dia, **nove empresas** assinaram um documento conjunto: Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI e Oracle.

No dia **3 de dezembro**, a **Cloudflare** anunciou que estará **totalmente pós-quântica em 2027**, antecipando em dois anos a meta que ela mesma tinha anunciado para 2029.

Vale ler a ordem com atenção. O aviso da NSA saiu um dia depois dos artigos, e ele mesmo menciona "descobertas recentes que impactam a segurança de alguns sistemas criptográficos em uso". Não está claro, no texto, que essas descobertas sejam sobre computadores quânticos.

É aí que boa parte da confusão começou, e é dela que este post trata.

## De onde vem o nome "pós-quântico"

O termo nasceu junto com a área. **Criptografia pós-quântica** é a criptografia projetada para resistir a ataques de um **computador quântico**.

A palavra "pós" sugere que estamos falando de algo depois de um evento: como se o computador quântico já tivesse chegado e a criptografia viesse na sequência, para resolver o problema.

Mas a ordem real das coisas é o contrário. **Nós não estamos consertando algo que quebrou. Estamos trocando a fechadura antes de existir a chave.** Fazemos isso há quase dez anos, e é por isso que o assunto é antigo e a urgência é nova.

O nome também carrega uma segunda confusão, mais séria: ele sugere que o único risco é o computador quântico. Como vamos ver adiante, existe outro risco em jogo, e ele não depende de nenhum computador novo existir.

Se você preferir um termo mais direto, **criptografia resistente a quântico** descreve melhor: ela não é "depois" de nada, ela **resiste** a algo. Os dois nomes convivem, mas saber o que cada um sugere ajuda a entender por que o tema confunde tanta gente.

## O que a criptografia atual faz, e por que ela é vulnerável

Para entender o risco, vale entender o que está em jogo.

Quase tudo que você faz na internet depende de dois serviços diferentes da criptografia, e eles são bem distintos:

**Criptografia** protege o conteúdo. É ela que impede que alguém leia o que você envia. Uma mensagem cifrada pode ser interceptada, mas não faz sentido para quem não tem a chave.

**Autenticação** prova com quem você está falando. É ela que garante que aquele site é mesmo o seu banco, e não uma página parecida feita para te enganar.

Os dois serviços dependem de um mesmo tipo de matemática, e é esse tipo que está em risco.

### RSA e curva elíptica, em termos simples

Existem duas famílias de criptografia que dominam a internet hoje, e as duas resolvem o mesmo problema: **duas pessoas que nunca se viram conseguem combinar uma chave secreta conversando em público**.

É um problema que parece impossível. Se eu e você estamos numa sala cheia de gente, como combinamos um segredo sem que ninguém escute? A resposta é uma matemática em que **fazer é fácil, desfazer é impraticável**.

**RSA**, criado em 1977 e usado em massa até hoje, se apoia na dificuldade de **fatorar números muito grandes**. Multiplicar dois números primos gigantes é rápido. Descobrir quais eram esses primos a partir do resultado é o problema inverso, e não se conhece atalho eficiente para ele.

**Curva elíptica** é uma família mais nova e mais eficiente, que se apoia num problema parecido chamado **logaritmo discreto**. Ela consegue o mesmo nível de segurança com chaves muito menores, e por isso virou padrão em conexões modernas: é o que protege a maior parte do tráfego HTTPS hoje.

Os dois funcionam. A questão é por quanto tempo.

### Por que o computador quântico derruba os dois de uma vez

Existe um detalhe que faz toda a diferença neste caso.

Durante décadas, RSA e curva elíptica foram atacados de forma independente. Uma descoberta que enfraquecia um nem sempre afetava o outro, porque os problemas matemáticos por trás são diferentes. Isso dava margem de manobra: se um caísse, o outro ainda estaria de pé.

Em 1994, **Peter Shor** descreveu um algoritmo que muda isso. Ele resolve os dois problemas de uma vez: tanto a fatoração quanto o logaritmo discreto. Os dois alicerces da criptografia de chave pública caem no mesmo ataque, e é por isso que a transição não é "trocar um algoritmo por outro melhor", e sim **trocar a base matemática de toda a internet**.

A boa notícia é que esse algoritmo exige um computador quântico de tamanho que ainda não existe. Voltamos a isso adiante, porque esse é exatamente o ponto onde a discussão fica interessante.

## Então é o computador quântico ou a IA?

Aqui está o coração do assunto, e a parte que quase todo texto sobre o tema embaralha.

São **dois caminhos diferentes**, com causas diferentes, prazos diferentes e consequências diferentes. As fontes não concordam sobre qual deles chega primeiro, e vale conhecer os dois em vez de escolher um lado.

### Caminho 1: o computador quântico

É o caminho clássico, o que deu nome à área. Um computador quântico grande o suficiente roda o algoritmo de Shor e quebra RSA e curvas elípticas.

**O obstáculo é de escala, e não é pequeno.** Os algoritmos conhecidos exigem **bilhões de qubits lógicos**. Os computadores quânticos de hoje trabalham na casa dos **milhares** de qubits, e a própria Cloudflare observa que quebrar a criptografia clássica exigiria um crescimento de 10 a 100 vezes. É um progresso enorme em relação a dez anos atrás, e ainda assim distante do necessário.

### Caminho 2: avanço matemático, acelerado por IA

É o caminho novo, e é o que mudou o tom da conversa em dezembro.

A ideia é que a IA serve como **agregadora de conhecimento humano**. Nenhuma pessoa consegue ler todos os artigos de matemática e criptografia publicados. Uma IA consegue, e isso permite **conectar ideias de áreas que não se falavam**.

Os quatro artigos da Anthropic, de 30 de novembro, são um exemplo disso. Eles descrevem estratégias novas para atacar problemas de **reticulados**, que são justamente a base da criptografia pós-quântica.

Vale sublinhar o que isso significa, porque é contraintuitivo: **esses artigos atacam a criptografia nova, não a antiga.** Eles não ajudam a quebrar RSA. Eles investigam se o ML-KEM e o ML-DSA, que são as alternativas recomendadas, são realmente sólidos.

### E por que isso não significa que a criptografia nova está quebrada

Aqui é onde a leitura precisa de calma, porque o susto do dia 30 foi grande e a resposta não ganhou a mesma manchete.

A Cloudflare respondeu com um post técnico explicando por que **a criptografia pós-quântica continua segura**, e dois pontos merecem atenção.

**Primeiro: o hardware não existe.** Os algoritmos descritos exigem um computador quântico ainda maior do que o necessário para quebrar RSA. Ou seja: **se um computador quântico vier a quebrar alguma coisa, ele quebra as curvas elípticas e o RSA antes dos reticulados.** A criptografia nova é o alvo mais difícil, não o mais fácil.

**Segundo: o tempo de execução é impraticável.** A Cloudflare descreve a pesquisa como um **"algoritmo galáctico"**: um algoritmo que só é eficiente em escala teórica, e que na prática exigiria **mais recursos do que existem na galáxia**. Nas estimativas do próprio artigo, atacar o ML-DSA custaria algo da ordem de `2^x` com `x` acima de mil, enquanto o nível de segurança alvo da instância menor é `2^128`.

**E o ponto que resume a mudança de mentalidade**, na frase mais útil que li sobre o tema:

> A IA não muda se um sistema criptográfico é seguro. Ela muda a velocidade com que entendemos qual é o nível exato de segurança dele.

Isso inverte a intuição. A IA não está quebrando a criptografia: ela está **medindo melhor** a criptografia. Isso pode revelar que uma margem era menor do que se pensava, o que é informação valiosa, e é por isso que os padrões são escolhidos com folga deliberada.

## O motivo que não depende de nenhuma aposta

Este é o ponto mais importante do post, e o que eu gostaria que você levasse dele.

Toda a discussão acima gira em torno de uma pergunta que ninguém sabe responder: **quando** a criptografia clássica cai. Ano que vem? Em 2035? Em 2045?

Existe um ataque, porém, que **não depende dessa resposta**: ele se chama **harvest now, decrypt later**, ou "colha agora, decifre depois".

O raciocínio é direto. Se alguém gravar hoje o tráfego cifrado e guardar, ele pode decifrar tudo quando a capacidade existir. Não é preciso prever nada: basta armazenar.

E a conta que importa não é sobre quando a quebra acontece, e sim sobre **por quanto tempo o dado precisa continuar secreto**:

- um dado que precisa ficar secreto por **10 anos**, e cuja quebra vem em **8**, já foi comprometido no momento em que foi gravado
- um dado que precisa ficar secreto por **2 anos** provavelmente está seguro

É por isso que a NSA escreve que **"adversários já estão coletando informações cifradas para decifrar quando a capacidade existir"**. A coleta é presente. A decifração é futura. E o dado gravado hoje não tem como ser reclassificado depois.

Esse argumento tem uma consequência editorial importante: ele vale **independentemente de quem estiver certo** sobre computador quântico ou IA. Mesmo que os dois caminhos demorem décadas, gravar tráfego já é um ataque viável.

## O que a NSA recomendou fazer agora

O aviso da NSA do dia 2 de dezembro vem com um documento de apoio, **"Immediate Actions to Push Toward Post-Quantum"**, que organiza a transição em seis passos.

Vale notar que o aviso é dirigido a **National Security Systems** (sistemas de segurança nacional dos Estados Unidos), não a toda organização. Mas os passos servem para qualquer ambiente, e é assim que eu os leria:

**1. Inventariar dependências criptográficas.** Descobrir onde a criptografia é usada: algoritmos de chave pública, assinaturas digitais e mecanismos de validação de firmware. Sem esse mapa, a migração não tem por onde começar.

**2. Priorizar assinaturas de firmware e raízes de confiança em hardware.** Este é o passo mais importante e o menos óbvio. **Hardware é o que você não consegue atualizar depois.** Um servidor que hoje tem uma raiz de confiança gravada em chip pode exigir substituição física em cinco anos, e isso muda completamente a conta. A NSA é explícita: falhar nisso "pode criar vulnerabilidades persistentes e exigir substituição cara de hardware".

**3. Exigir CNSA 2.0 em compras.** Para equipamento novo, especificar os algoritmos aprovados já na aquisição, e dar preferência a produtos validados.

**4. Montar plano de transição para o que já está instalado.** Incluindo a possibilidade de substituição de hardware quando necessário.

**5. Garantir agilidade criptográfica.** O sistema precisa ter processamento, memória e capacidade suficientes para **trocar de algoritmo depois**. Isso é um requisito de projeto, e é o que separa quem consegue migrar rápido de quem fica preso.

**6. Rastrear e reportar os sistemas vulneráveis.** Saber onde eles estão e acompanhar até serem resolvidos.

Sobre o que fazer tecnicamente primeiro, o documento é prático: **TLS é onde se colhe o ganho mais rápido com menos interrupção**. Migrar servidores e balanceadores para TLS 1.3 com configurações pós-quânticas habilitadas resolve a maior parte do tráfego, e o padrão de intercâmbio híbrido é o **RFC 10024**, que define combinações como `X25519MLKEM768`.

A palavra "híbrido" merece uma explicação, porque é uma boa notícia.

## O que é híbrido, e por que ninguém precisa escolher um lado

Quando surgem algoritmos novos, a reação natural é desconfiar: e se o novo tiver um problema que ninguém viu ainda?

Os algoritmos híbridos resolvem exatamente esse medo, e a ideia é elegante. Em vez de escolher entre o antigo e o novo, **usa-se os dois ao mesmo tempo**: a chave final combina uma troca clássica com uma pós-quântica.

A consequência prática é reconfortante: **para quebrar a conexão, seria preciso quebrar os dois algoritmos de uma vez.** Se o novo tiver uma falha desconhecida, o clássico segura. Se o clássico cair para um computador quântico, o novo segura.

É por isso que a migração já está em andamento sem alarde: **os quatro navegadores principais já negociam troca de chaves híbrida pós-quântica por padrão**. É bem provável que você esteja usando criptografia pós-quântica agora, neste momento, sem ter feito nada para isso.

## Onde está a parte que ainda falta

Aqui vem o detalhe mais importante desta seção, e é o que explica por que a Cloudflare correu.

Lembra que criptografia e autenticação são serviços diferentes? Pois bem:

- a **troca de chaves** (criptografia) já está híbrida e pós-quântica na maior parte do tráfego
- os **certificados** (autenticação) ainda são clássicos

Ou seja: **boa parte da internet já protege o conteúdo, mas ainda prova identidade com RSA ou curva elíptica.**

A Cloudflare explica por que fez nessa ordem, e o raciocínio é bom. Alguém pode gravar seu tráfego hoje e decifrar depois, então o que precisa ficar secreto por anos exige criptografia pós-quântica **agora**. Já a autenticação é diferente: **quebrar um certificado no futuro não revela conversas que já aconteceram**, porque ele valida o presente, não o passado.

Por isso a autenticação podia vir depois. O que mudou em dezembro foi o prazo: substituir certificados em toda a internet leva **anos**, e se o relógio está correndo mais rápido, é preciso começar antes.

A Cloudflare chama isso de trocar o WebPKI, o sistema de certificados em que os navegadores confiam, e a peça-chave é um formato novo chamado **Merkle Tree Certificate (MTC)**, com as primeiras emissões previstas para o começo de 2027.

## O que é o ML-KEM, o padrão recomendado pelo NIST

Se você ouvir falar de "ML-KEM" e quiser saber o que é, a resposta é direta: **é o algoritmo que substitui o RSA na função de combinar chaves**.

ML-KEM quer dizer **Module-Lattice-Based Key-Encapsulation Mechanism**, e está no padrão **FIPS 203** do NIST, publicado em **13 de agosto de 2024**.

Vale destrinchar as três partes do nome:

**KEM (Key-Encapsulation Mechanism)** é um mecanismo de encapsulamento de chave. Ele faz exatamente o que o RSA e o Diffie-Hellman fazem hoje: permite que duas partes, conversando em público, combinem uma chave secreta que só elas conhecem. A diferença é que um KEM foi projetado para essa finalidade específica, e não como subproduto de outra operação.

**Lattice (reticulado)** é a estrutura matemática que dá a segurança. Reticulados são conjuntos de pontos organizados em padrões regulares em várias dimensões, e o problema difícil por trás deles se chama **Module-LWE** (Module Learning With Errors). A base é diferente da fatoração e do logaritmo discreto, e é por isso que o algoritmo de Shor não a alcança.

**Module** indica a variação específica usada, escolhida por equilibrar segurança e tamanho.

O padrão define **três conjuntos de parâmetros**, em ordem crescente de segurança e decrescente de desempenho:

| Parâmetro | Uso típico |
|---|---|
| **ML-KEM-512** | segurança menor, melhor desempenho |
| **ML-KEM-768** | equilíbrio, e é o usado no híbrido dos navegadores |
| **ML-KEM-1024** | segurança maior, exigido pelo CNSA 2.0 |

Existe um companheiro para assinaturas digitais, o **ML-DSA** (FIPS 204), que faz o papel que o RSA faz na autenticação. E um terceiro, o **SLH-DSA** (FIPS 205), para casos que precisam de uma abordagem diferente.

Um detalhe honesto sobre o padrão: o próprio NIST registrou em **17 de novembro de 2025** que identificou um problema no FIPS 203, a ser corrigido numa revisão futura. Vale acompanhar a errata, que está publicada junto do documento.

## O que fazer como usuário

Depois de todo esse caminho, a parte prática. E aqui vale ser honesto sobre o que está e o que não está nas suas mãos.

### O que já está resolvido, provavelmente sem você saber

**Atualize seu navegador.** Se você usa Chrome, Firefox, Safari ou Edge em versão recente, a troca de chaves híbrida pós-quântica já vem por padrão. É a coisa mais fácil da lista e provavelmente já está feita.

**Prefira sites que já migraram.** A Cloudflare protege 73% das conexões humanas à sua rede com criptografia pós-quântica, e faz isso para todos os planos, incluindo o gratuito. Não é um recurso pago.

**Mantenha o sistema atualizado.** As atualizações trazem suporte pós-quântico em bibliotecas e serviços com uma frequência que passa despercebida.

### O que não é afetado, apesar do susto

Vale dizer com clareza, porque gera confusão: **o computador quântico não quebra senhas nem a autenticação em dois fatores.**

O algoritmo de Shor ataca a criptografia de **chave pública**. Senhas são protegidas por funções de hash e por criptografia simétrica, que se comportam de forma diferente: o melhor ataque conhecido contra elas reduz a segurança pela metade, o que se resolve dobrando o tamanho da chave.

É por isso que a recomendação de usar senhas longas, únicas, e ativar dois fatores **continua valendo exatamente como antes**. Essas práticas não pedem atualização nenhuma.

### O que você não controla

E aqui está a verdade desconfortável, que vale dizer sem rodeio: **como usuário, você depende de quem opera o serviço.**

Se o seu banco não migrou, o certificado dele é clássico e você não tem como mudar isso. Se a sua operadora não usa pós-quântico na infraestrutura dela, o tráfego também não muda. A sua margem de ação é escolher fornecedores que levam o assunto a sério, e **perguntar** é uma forma legítima de pressionar.

Para quem tem um servidor ou um site próprio, a situação é diferente e mais concreta: aí você tem alavancas, e são as do passo 6 deste post.

### Um teste que vale para quem administra servidor

Se você cuida de infraestrutura, os seis passos da NSA são o roteiro. E o mais urgente é o menos glamouroso: **fazer o inventário**.

Sem saber onde a criptografia clássica está em uso, ninguém consegue planejar nada. Comece pelo que não dá para atualizar depois: firmware, assinaturas de atualização e raízes de confiança em hardware. É o item que a NSA chama de prioritário, e é o que tem prazo mais longo por natureza.

## Extra: testando chaves pós-quânticas no seu terminal

Se você já usou `ssh-keygen` para gerar um par de chaves, vai reconhecer a ideia. O **OpenSSL** faz o mesmo para algoritmos pós-quânticos, e o suporte chegou na versão **3.5**, lançada em abril de 2025.

Antes de tudo, confira o que a sua versão oferece:

```bash
openssl version
openssl list -kem-algorithms | grep -i ml-kem
openssl list -signature-algorithms | grep -iE "ml-dsa|slh-dsa"
```

Se os dois últimos comandos não retornarem nada, sua versão ainda não tem suporte. No macOS, por exemplo, o `openssl` do sistema é na verdade o **LibreSSL**, que não traz esses algoritmos; a saída costuma ser instalar um OpenSSL 3.5 via Homebrew ou usar um contêiner.

### Gerando um par de chaves ML-KEM

O ML-KEM serve para **combinar uma chave secreta**, então o par de chaves tem esse propósito:

```bash
# gera a chave privada
openssl genpkey -algorithm ML-KEM-768 -out mlkem768.key

# extrai a chave pública
openssl pkey -in mlkem768.key -pubout -out mlkem768.pub

# inspeciona
openssl pkey -in mlkem768.key -text -noout
```

A estrutura é a mesma do `ssh-keygen`: uma chave privada, uma pública derivada dela, e a pública é a que você distribui.

### Gerando um par de chaves ML-DSA e assinando um arquivo

Para **assinatura digital**, o algoritmo é o ML-DSA, e o fluxo é o de sempre: gerar, assinar, verificar.

```bash
# gera o par
openssl genpkey -algorithm ML-DSA-65 -out mldsa65.key
openssl pkey -in mldsa65.key -pubout -out mldsa65.pub

# assina um arquivo
openssl pkeyutl -sign -inkey mldsa65.key -rawin -in documento.txt -out documento.sig

# verifica a assinatura
openssl pkeyutl -verify -pubin -inkey mldsa65.pub -rawin -in documento.txt -sigfile documento.sig
```

A verificação responde com `Signature Verified Successfully`. Testei os seis comandos acima num OpenSSL 3.5.10 antes de publicar, e todos funcionam como descrito.

### O preço: chaves e assinaturas muito maiores

Aqui está o detalhe que surpreende, e que explica por que a migração não é só trocar um nome de algoritmo.

Medi os tamanhos dos arquivos gerados e comparei com RSA de 3072 bits, que é o equivalente clássico em nível de segurança:

| Chave | Tamanho |
|---|---|
| RSA-3072, privada | 2.484 bytes |
| RSA-3072, pública | **625 bytes** |
| ML-KEM-768, privada | 3.439 bytes |
| ML-KEM-768, pública | **1.686 bytes** |
| ML-DSA-65, privada | 5.604 bytes |
| ML-DSA-65, pública | **2.726 bytes** |

A chave pública do ML-DSA-65 é **mais de quatro vezes maior** que a do RSA equivalente. Não parece muito em um arquivo, mas multiplique por todos os certificados que um navegador guarda, e por cada handshake em uma conexão de alta escala, e a conta deixa de ser irrelevante.

É por isso que existe tanta pesquisa em torno de formatos mais econômicos, como os **Merkle Tree Certificates** que a Cloudflare está construindo, e por isso que o tamanho das chaves é um assunto de engenharia, e não só de matemática.

## O que o futuro espera

Fechando, três coisas que me parecem claras olhando para o que aconteceu em dezembro.

**Criptografia ágil deixa de ser refinamento e passa a ser requisito.** A NSA listou capacidade de trocar algoritmos como item de preparação, e isso é uma mudança de critério de compra. Sistemas que não conseguem atualizar algoritmos vão exigir substituição de hardware, e a conta dessa decisão está sendo feita agora, em contrato, e não no futuro.

**A autenticação é a próxima fronteira.** A criptografia já foi resolvida em boa parte, e o trabalho agora é com certificados. É um serviço que quebra em outra dimensão: ele não guarda segredo, ele prova identidade. E uma prova de identidade quebrada permite algo pior do que ler uma conversa, que é se passar por alguém.

**E o mais importante: a data importa menos do que a direção.** Ninguém sabe quando a criptografia clássica cai, e as fontes divergem sobre isso de forma honesta. O que praticamente todas concordam é que **a transição leva anos e precisa começar antes**.

É por isso que a notícia de dezembro não é sobre um computador que ficou pronto. É sobre um grupo grande de organizações concluindo que **esperar é mais caro do que começar**.

## Resumo

- **Pós-quântico** é a criptografia feita para resistir a um computador quântico. O nome engana: ela não vem "depois" de nada, ela resiste a algo. **Criptografia resistente a quântico** descreve melhor.
- **RSA e curva elíptica** são as duas famílias que protegem a internet hoje. O algoritmo de **Shor**, de 1994, derruba as duas no mesmo ataque, porque resolve a fatoração e o logaritmo discreto de uma vez.
- **São dois caminhos em jogo**, e as fontes divergem sobre qual chega primeiro: o **computador quântico** (precisa de bilhões de qubits, hoje são milhares) e o **avanço matemático acelerado por IA**.
- **Os artigos de 30 de novembro atacam a criptografia nova, não a antiga.** A Cloudflare explica por que o ML-KEM continua seguro: o ataque exigiria mais recursos do que existem na galáxia.
- **O argumento que não depende de aposta** é o *harvest now, decrypt later*: gravar tráfego cifrado hoje e decifrar depois. Se o dado precisa ficar secreto por mais tempo do que a quebra leva para chegar, ele já está comprometido.
- **O que a NSA recomenda** são seis passos, começando por inventariar dependências criptográficas e priorizando o que não dá para atualizar depois: firmware e raízes de confiança em hardware.
- **O ML-KEM** é o padrão do NIST (FIPS 203) que substitui o RSA na combinação de chaves. A base são os reticulados, e há três conjuntos de parâmetros.
- **Como usuário**, o básico já está feito: mantenha o navegador atualizado. Senhas e dois fatores não são afetados por quântico.
- **Se você administra servidor**, o roteiro é o da NSA, e o primeiro passo é o inventário.

## Fontes

- [Project Quantum Leap: Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/) — o anúncio da antecipação, a nova linha do tempo e o raciocínio sobre a ordem entre criptografia e autenticação
- [Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/) — a resposta técnica aos artigos da Anthropic, com a explicação do algoritmo galáctico e da escala necessária
- [NSA Advises Immediate Transition to Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) — o aviso do dia 2 de dezembro, com os seis passos e a menção ao CNSA 2.0
- [Immediate Actions to Push Toward Post-Quantum](https://www.aha.org/system/files/media/file/2026/12/national-security-agency-cybersecurity-advisory-immediate-actions-to-push-toward-post-quantum-december-2026.pdf) — o documento de apoio da NSA, com o detalhamento dos passos e a prioridade em firmware
- [Joint statement on transition to post-quantum cryptography](https://openai.com/index/joint-statement-post-quantum-cryptography/) — o documento assinado por Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI e Oracle
- [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final) — a especificação do ML-KEM, com os três conjuntos de parâmetros e a nota de errata
- [RFC 10024: Hybrid Key Agreement Mechanisms for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024.pdf) — o padrão dos intercâmbios híbridos, como `X25519MLKEM768`, citado pela NSA
- [NSA: Post-Quantum Cryptography, a Digital Armor](https://www.nsa.gov/Cybersecurity/Post-Quantum-Cryptography-Resource-Hub/Article-Display/Article/4616296/post-quantum-cryptography-a-digital-armor/) — a explicação da NSA sobre harvest now, decrypt later
- [Accelerating Mozilla's post-quantum cryptography transition](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) — como um dos maiores navegadores está conduzindo a migração
- [Is Your Browser Quantum-Safe?](https://www.postquantumsecurity.org/publications/browsers_pqc.html) — comparação do suporte pós-quântico entre Chrome, Safari, Firefox e Edge
- [EUROPOL: Harvest now, decrypt later](https://www.europol.europa.eu/publications-events/publications/harvest-now-decrypt-later) — o mesmo risco descrito pela agência europeia, útil como leitura independente
