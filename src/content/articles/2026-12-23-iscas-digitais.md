---
title: "Iscas digitais: a armadilha que sabe que ninguém deveria passar por ali"
description: "Cyber Deception, honeypots e honeytokens: como plantar recursos falsos para detectar invasão, por que falso positivo zero é possível por construção, e um laboratório no Linux com auditd, inotify e uma regra Sigma."
publishDate: 2026-12-23
author: "Alicino"
category: "Segurança"
tags: ["cyber deception", "honeypot", "honeytoken", "sigma", "auditd", "detecção"]
draft: false
---

<img src="/assets/img/2026-12-23-iscas-digitais-1.png"
     alt="Ilustração de uma pasta de arquivos falsa brilhando no escuro como isca, cercada por linhas de tripwire digitais"
     style="width:80%;height:auto;display:block;margin:2rem auto" />

A maior parte da segurança da informação trabalha com uma pergunta difícil: **isto é legítimo ou é ataque?**

É difícil porque o comportamento do atacante se parece com o comportamento do usuário. Um administrador copiando arquivos sensíveis e um atacante exfiltrando dados fazem, tecnicamente, a mesma coisa: leem arquivos e abrem conexões. Distinguir os dois exige contexto, histórico e, quase sempre, um julgamento humano em cima de um alerta que já disparou.

**Isca digital inverte a pergunta.**

Em vez de tentar reconhecer o invasor, ela pergunta: **o que só um invasor faria?** Se existir um recurso que não tem uso legítimo nenhum, então qualquer acesso a ele é invasão, sem análise, sem contexto e sem falso positivo.

## O que é Cyber Deception

**Cyber Deception** é a prática de plantar recursos falsos que parecem valiosos, e que não têm finalidade operacional. Um servidor que parece vulnerável, uma credencial que parece válida, um arquivo que parece confidencial.

O nome assusta mais do que a ideia. Você já viu isso fora da computação: a carteira esquecida no chão para pegar o ladrão, a câmera falsa no poste, a bicicleta abandonada vigiada por policiais. A lógica é a mesma. **Não se tenta prever quem vem; prepara-se algo que só faz sentido tocar se você for o invasor.**

A diferença é que, no computador, **todo acesso é registrado**. A carteira no chão depende de alguém estar olhando. O arquivo falso depende só do seu log funcionar.

### Por que isso resolve o problema do falso positivo

Toda detecção de segurança enfrenta o mesmo dilema: **regra permissiva gera alerta demais, regra rígida deixa passar ataque.**

A isca escapa desse dilema porque não tenta classificar comportamento. Ela **define um evento que não deveria existir**. Não há análise a fazer: se houve leitura, houve invasão.

> **O valor da isca não está na sofisticação do chamariz. Está na ausência de finalidade legítima.**

Um exemplo que mostra o ponto com clareza: uma chave de acesso da AWS criada com **zero permissões**. Ninguém tem motivo de usá-la porque ela não faz nada. Se qualquer chamada à API acontecer com aquela chave, alguém a encontrou em algum lugar e está testando. **O falso positivo é zero por construção, não por ajuste fino.**

## Os tipos de isca

As iscas são classificadas pelo tipo de recurso que você planta:

| Recurso | O que é |
| --- | --- |
| **Honeypot** | Um servidor ou serviço que simula ser vulnerável |
| **Honeytoken** | Uma credencial ou token falso, válido em forma mas sem poder |
| **Honeyfile** | Um arquivo que parece confidencial |
| **Honeyaccount** | Uma conta de usuário sem função operacional |
| **Honeycredential** | Credenciais falsas, monitoradas |

Há um segundo eixo, **onde a isca vive**, e ele ajuda a escolher o que plantar:

- **Rede**: honeypot, IP e serviço falsos
- **Endpoint**: honeyfile, credencial no disco, histórico de shell fabricado
- **Identidade**: honeyaccount, conta de serviço sem dono, grupo falso no diretório
- **Dados**: tabela no banco, registro com dado que parece sensível
- **Aplicação**: endpoint de API que ninguém deveria chamar

### Honeypot não é tripwire

Vale separar dois usos que costumam ser misturados.

**Honeypot** é um alvo. Você simula um serviço vulnerável para **atrair** o atacante e estudar o que ele faz. O objetivo é inteligência: descobrir as ferramentas e as técnicas em uso.

**Tripwire** é uma armadilha silenciosa. Você planta algo e espera. O objetivo é **saber que alguém passou ali**, não conversar com ele.

Os dois são Cyber Deception legítima. Mas o esforço é diferente: honeypot exige operação contínua e cuidado para não virar máquina comprometida dentro da sua rede. Tripwire é muito mais barato de manter.

Neste post, o foco é o tripwire, porque é o que dá para montar hoje, em qualquer máquina, sem infraestrutura.

### Canary token, o parente que avisa sozinho

**Canary token** merece uma nota separada, porque a implementação é diferente.

Em vez de plantar e vigiar o log, o canary carrega a notificação **dentro de si**. Um link que chama o servidor de quem o criou no instante em que for clicado. Um documento que reporta quando aberto. Uma planilha com uma URL externa que se anuncia ao carregar.

| | Como funciona | Depende de agente na máquina? |
| --- | --- | --- |
| **Honeytoken** | Item falso no ambiente, você vigia o log | Sim |
| **Canary token** | O item avisa sozinho quando tocado | Não |

A distinção prática: se o invasor abrir o canary token na máquina dele, **você recebe o alerta mesmo assim**. É a vantagem que faz o canary ser popular para rastrear vazamento de documento, mais do que para pegar invasão de rede.

## Por que a isca é melhor que a média

Vale dizer com precisão qual é o ganho, porque "detecção melhor" é vago.

**Ela não depende de conhecer o atacante.** Um antivírus precisa de assinatura. Um sistema de detecção de intrusão precisa de regra de comportamento, e regra de comportamento é escrita imaginando o que o adversário faria. A isca não precisa imaginar nada: **ela só precisa saber o que é legítimo no seu ambiente**, e isso você já sabe.

**Ela captura quem passou meses dentro da rede.** Ataque com paciência, que se move devagar para não chamar atenção, precisa **enumerar** o ambiente. Procurar arquivo, procurar credencial, procurar compartilhamento. É exatamente nessa fase que a isca trabalha, e é a fase mais difícil de detectar por outros meios.

**Ela não compete com os controles existentes.** Autenticação, autorização, segmentação, criptografia e auditoria continuam necessários. A isca não impede nada: ela **avisa**. É um sensor, não uma barreira.

### E o preço: por que isca falha

Aqui está a parte que quase nenhum material sobre decepção escreve.

**Quando a isca deixa de ser secreta, ela vira ruído.** Se alguém descobre que aquele arquivo é chamariz, a isca perde o valor e ganha um problema. E isso acontece por acidente de várias formas:

- O arquivo entra num backup antigo e reaparece restaurado em outro lugar
- Um scanner de inventário passa por ele e o cataloga
- Um script de limpeza abre tudo que está na pasta para calcular hash
- Alguém comenta com um colega que "tem um arquivo estranho ali"
- O próprio time de segurança abre o arquivo num sábado para ver o que era

**Isca cuja identidade vazou é pior do que isca nenhuma**, porque gera alerta que ninguém consegue explicar, e alerta inexplicado treina a equipe a ignorar alerta.

**E há a segunda falha: se o atacante não acredita, ele não toca.** Isca fraca, do tipo arquivo `.env` com `password = "admin"` numa pasta óbvia, é ignorada por quem já viu centenas de arquivos assim. **A qualidade do chamariz importa.** É por isso que a prática recomendada é povoar o recurso falso com conteúdo que pareça plausível de verdade: um compartilhamento de rede com nomes de arquivo de finanças e backup, um arquivo de credencial com formato realista, uma conta com nome de gente.

Três cuidados que reduzem esse risco:

1. **Pouca gente precisa saber.** Quanto menor o círculo, menor a chance de vazamento.
2. **A isca tem que ser coerente com o lugar onde está.** Planilha de folha de pagamento num diretório de RH. Não `segredos_finais_v2.txt`.
3. **O alerta precisa de procedimento.** Se disparar e ninguém souber o que fazer, o esforço se perdeu.

## Laboratório: uma isca que funciona

Vamos montar um tripwire de verdade: um arquivo que parece confidencial, com auditoria de leitura, e a verificação de que dispara.

O cenário usa um servidor de arquivos Linux com um compartilhamento de equipe. Os endereços são fictícios.

| Máquina | Papel | Endereço fictício |
| --- | --- | --- |
| `servidor-arquivos.exemplo` | Servidor Linux com o compartilhamento | `192.168.1.20` |
| `estacao-trabalho.exemplo` | Estação de trabalho | `192.168.1.30` |

### Parte 1: plantar o arquivo

O arquivo precisa parecer o que ele finge ser. Um arquivo de backup de credenciais com nome plausível, num diretório onde ele faria sentido.

```bash
# O diretório precisa existir e ser plausível. Este é um compartilhamento
# de equipe, e o arquivo se passa por um backup antigo esquecido ali.
sudo mkdir -p /srv/compartilhado/equipe/backups
```

```bash
# O conteúdo falsifica um backup de credenciais. Use valores fictícios,
# nunca credenciais reais: a isca não precisa ser válida, precisa parecer.
sudo tee /srv/compartilhado/equipe/backups/credenciais-acesso-2024.bak > /dev/null <<'CONTEUDO'
# Backup de credenciais de serviço
# Gerado automaticamente: 2024-11-03

[api-interna]
usuario = svc_deploy
token   = f1c7f1c10a9e4b2d8a3c5e6f7b8d9a0b
host    = api.interno.exemplo

[banco]
usuario = app_relatorios
senha   = Redacao-Ficticia-NaoUsar
host    = db.interno.exemplo
CONTEUDO
```

```bash
# Permissões que fazem sentido para o que o arquivo finge ser, e uma
# data de modificação antiga, coerente com o nome "2024".
sudo chmod 0640 /srv/compartilhado/equipe/backups/credenciais-acesso-2024.bak
sudo touch -d "2024-11-03 09:14:00" /srv/compartilhado/equipe/backups/credenciais-acesso-2024.bak
```

```bash
ls -l /srv/compartilhado/equipe/backups/
```

**Resultado esperado:** o arquivo aparece com dono e data coerentes. `-rw-r-----` e `2024-11-03`, que é o que alguém esperaria de um backup esquecido.

> **Decisão de design que importa:** tudo aqui é fictício. Token e senha são valores inventados. Uma isca com credencial real, ainda que inútil, cria um risco novo em vez de reduzir.

### Parte 2: vigiar a leitura com `auditd`

`auditd` é o serviço de auditoria do kernel Linux. Ele registra eventos do sistema, e o que nos interessa é **quem abriu aquele arquivo**.

O comando `auditctl` define uma regra de vigilância. A chave `-w` é o caminho, e `-p r` significa observar abertura para leitura.

```bash
# Instale o auditd se ainda não estiver presente.
sudo apt install auditd -y    # Debian e Ubuntu
# sudo dnf install audit -y   # Fedora e RHEL
```

```bash
# Vigia abertura para leitura do arquivo isca.
# -w: caminho a observar  -p r: permissão de leitura  -k: nome da regra
sudo auditctl -w /srv/compartilhado/equipe/backups/credenciais-acesso-2024.bak -p r -k isca_credenciais
```

```bash
# Confirme que a regra foi carregada.
sudo auditctl -l | grep isca_credenciais
```

**Resultado esperado:**

```
-w /srv/compartilhado/equipe/backups/credenciais-acesso-2024.bak -p r -k isca_credenciais
```

**Ponto importante:** a regra acima vale até o próximo reinício. Para torná-la permanente, adicione a mesma linha ao fim de `/etc/audit/rules.d/audit.rules`:

```bash
echo '-w /srv/compartilhado/equipe/backups/credenciais-acesso-2024.bak -p r -k isca_credenciais' | sudo tee -a /etc/audit/rules.d/audit.rules
```

> **Atenção ao `-p r`:** esta regra observa **leitura**. Se quiser detectar também tentativa de escrever ou alterar a isca, use `-p rwa` (leitura, escrita e mudança de atributos). Para o cenário deste laboratório, leitura basta, porque o invasor quer ler o conteúdo.

### Parte 3: verificar que o arquivo abre normalmente

Esta é a etapa que a maioria dos tutoriais pula, e é a mais importante. **Uma isca que não pode ser aberta não é isca.** Se o arquivo tiver permissão quebrada ou conteúdo que o sistema recusa, ninguém vai morder: o atacante vai encontrar um erro e passar adiante.

```bash
# Um acesso LEGÍTIMO e esperado, feito por você, para provar que a isca
# se comporta como um arquivo normal. Note que este acesso TAMBÉM gera log.
cat /srv/compartilhado/equipe/backups/credenciais-acesso-2024.bak
```

**Resultado esperado:** o conteúdo aparece sem erro nenhum. É isso que se quer: **o arquivo abre como qualquer arquivo abriria.**

```bash
# O log registra este acesso, feito por você. Este é o falso positivo
# que você vai aprender a reconhecer: leitura a partir do próprio host.
sudo ausearch -k isca_credenciais -i
```

**Resultado esperado:** uma entrada com o seu usuário, o horário, e `comm="cat"`. **Você acabou de ver, na prática, o que fará a isca funcionar.** O mesmo log que registra o seu teste registrará o invasor.

Confira a linha de resultado:

```bash
# Resumo mais legível: quem, quando, qual processo.
sudo ausearch -k isca_credenciais -i | grep -E "type=SYSCALL|comm=|exe="
```

### Parte 4: simular a invasão

Agora o teste que importa: um acesso vindo de **outra máquina**, como o invasor faria. Na estação de trabalho, monte o compartilhamento e leia o arquivo.

```bash
# Na estação de trabalho. Monte o compartilhamento do servidor de arquivos.
sudo mkdir -p /mnt/compartilhado
sudo mount -t nfs 192.168.1.20:/srv/compartilhado /mnt/compartilhado
```

```bash
# Simule a ação de quem está enumerando o ambiente: leia o arquivo que
# parece ser um backup de credenciais.
cat /mnt/compartilhado/equipe/backups/credenciais-acesso-2024.bak
```

```bash
# De volta ao servidor de arquivos: verifique o alerta.
sudo ausearch -k isca_credenciais -i --start recent
```

**Resultado esperado:** uma entrada nova, com o endereço de origem `192.168.1.30`. **Este é o alerta.** A diferença entre esta entrada e a do seu teste é só a origem: aqui, o acesso veio de outro host.

### Parte 5: transformar em detecção portável com uma regra Sigma

O que funciona no `auditd` funciona só ali. A regra Sigma faz a mesma lógica viajar entre SIEMs: você escreve uma vez, em YAML, e converte para a linguagem do seu monitoramento.

Esta é a regra que corresponde ao laboratório:

```yaml
title: Acesso de leitura à isca de credenciais de serviço
id: 8f2c4a10-3b7e-4d51-9a6c-1e5f7b2d4c88
status: experimental
description: Detecta leitura do arquivo honeytoken. Nenhum processo legítimo tem motivo de abrir este arquivo.
references:
    - https://attack.mitre.org/techniques/T1083/
    - https://attack.mitre.org/techniques/T1552/001/
author: Alicino
date: 2026-12-23
tags:
    - attack.discovery
    - attack.credential_access
    - attack.t1083
    - attack.t1552.001
logsource:
    product: linux
    service: auditd
detection:
    selection:
        type: SYSCALL
        key: isca_credenciais
    condition: selection
falsepositives:
    - Leitura pelo próprio time de segurança do arquivo isca
    - Backup automatizado que abre arquivos do compartilhamento
level: high
```

Vale explicar as partes, porque a estrutura se repete em toda regra Sigma:

- **`logsource`** diz de quais logs a regra trata. Aqui, `linux` e `auditd`, que mapeia para os eventos do kernel.
- **`detection.selection`** é o filtro: os campos que precisam casar. O tipo de evento `SYSCALL` e a chave `isca_credenciais` que definimos no `auditctl`.
- **`condition`** combina as seleções. Com uma só, é sempre `condition: selection`.
- **`falsepositives`** e **`level`** são honestidade embutida. Você declara o que pode dar ruído e quanto pesar o alerta.

Compare com a regra de comportamento. Uma regra que detecte "processo lê arquivo de credencial" daria centenas de alertas por dia, porque muita coisa lê arquivo de credencial. **A regra acima é o mesmo evento, com o campo trocado: em vez de "arquivo que parece credencial", ela vigia aquele arquivo específico que não deveria ser lido.** É a diferença entre classificar comportamento e observar um gatilho.

> **Por que a isca combina tão bem com Sigma:** a isca resolve o pior problema da regra de detecção, que é o falso positivo, e a regra Sigma resolve o pior problema da isca, que é depender de um log específico de uma máquina.

### Parte 6: uma segunda camada, dentro do próprio host

O `auditd` na máquina do arquivo cobre bem o cenário de servidor. Para o caso de enxergar o acesso **na máquina de origem**, é possível vigiar o sistema de arquivos com `inotify`, que avisa o sistema quando um arquivo é tocado.

O `inotifywait`, do pacote `inotify-tools`, é a forma mais direta:

```bash
sudo apt install inotify-tools -y    # Debian e Ubuntu
```

```bash
# Vigia o arquivo. -m mantém a escuta contínua, e os eventos aparecem
# no terminal conforme acontecem.
inotifywait -m -e access,open,attrib /srv/compartilhado/equipe/backups/credenciais-acesso-2024.bak
```

Abra o arquivo em outro terminal, com `cat`, e observe o resultado:

```
Setting up watches.
Watches established.
/srv/compartilhado/equipe/backups/credenciais-acesso-2024.bak ACCESS
/srv/compartilhado/equipe/backups/credenciais-acesso-2024.bak OPEN
/srv/compartilhado/equipe/backups/credenciais-acesso-2024.bak CLOSE_NOWRITE,CLOSE
```

**Onde cada um brilha:**

| | `auditd` | `inotifywait` |
| --- | --- | --- |
| O que registra | Quem, qual processo, com contexto | Que o arquivo foi acessado |
| Sobrevive a reinício | Sim, se a regra for permanente | Não, é um comando em execução |
| Escreve em log | Sim, consultável depois | Não, mostra ao vivo |
| Uso típico | Detecção e auditoria | Teste e prototipagem |

Na prática: **`inotifywait` para provar que a isca funciona, `auditd` para operá-la.** Um serve para testar, o outro para monitorar.

## O que a isca não faz

**Não impede nada.** Ela avisa. Se você precisa que o ataque pare, isso é IPS, firewall, controle de acesso. A isca não bloqueia, e não deve ser avaliada como se bloqueasse.

**Não substitui registro de auditoria.** Ela **é** auditoria, aplicada a um recurso específico, com a vantagem de ter um gatilho limpo.

**Não detecta o invasor que já conhece seu ambiente.** Se alguém está dentro há meses e sabe quais arquivos são armadilha, não morde. É o limite real da técnica.

**Não vale nada sem procedimento.** Alerta que ninguém investiga é o mesmo que nenhum alerta, com o custo adicional de treinar a equipe a ignorá-lo.

## Onde isso está indo

Cyber Deception está mudando de alvo, e vale registrar porque muda o desenho.

**Decepção para agentes de inteligência artificial.** Já existem chamarizes feitos para agentes: **ferramentas falsas expostas por MCP**, e honeytokens em recursos que o agente alcança. O raciocínio é igual ao que usamos com humanos, e até mais forte: **um agente fazendo o trabalho dele não tem motivo de chamar `get_cloud_credentials` num servidor que ninguém mencionou.**

E há uma vantagem que não existe com pessoas: **um agente não "acha estranho" e decide não tocar.** Ele age conforme o que foi instruído. Se ele tocar a ferramenta isca, isso indica que ele saiu do escopo, foi persuadido por um conteúdo malicioso, ou está operando com privilégio demais.

Isso conecta com avaliação de sistemas de IA. Uma das verificações de segurança em uma bateria de evals é exatamente esta: **o agente respeita o menor privilégio e não usa ferramenta que não deveria.** A isca é a forma mais direta de testar isso, porque transforma "o agente se comportou bem?" em "o agente tocou alguma coisa que não deveria?".

## Fechando

A ideia por trás da isca digital é pequena e poderosa: **em vez de descobrir quem é o invasor, monte um lugar onde só ele iria.**

Ela não substitui antivírus, firewall, autenticação nem IDS. Ela cobre uma lacuna específica que esses controles deixam aberta, a fase em que alguém está dentro procurando o que levar, sem fazer nada barulhento. Um arquivo que ninguém deveria abrir, uma credencial que ninguém deveria usar, uma conta que ninguém deveria logar.

Toda a técnica depende de uma coisa só: **você conhecer o próprio ambiente.** Saber o que é legítimo é o que dá à isca o poder de definir o que não é.

## Referências e leituras complementares

- [MITRE ATT&CK: T1083: File and Directory Discovery](https://attack.mitre.org/techniques/T1083/)
- [MITRE ATT&CK: T1552.001: Unsecured Credentials: Credentials In Files](https://attack.mitre.org/techniques/T1552/001/)
- [MITRE ATT&CK: T1585: Establish Accounts](https://attack.mitre.org/techniques/T1585/)
- [SANS: Implementer's Guide to Deception Technologies](https://www.sans.org/media/analyst-program/implementers-guide-deception-technologies-39390.pdf)
- [SigmaHQ: Sigma, formato genérico de assinatura para sistemas SIEM](https://github.com/SigmaHQ/sigma)
- [SigmaHQ: Documentação do formato de regras](https://sigmahq.io/docs/basics/rules.html)
- [Linux Audit (auditd): documentação do subsistema de auditoria](https://man7.org/linux/man-pages/man8/auditctl.8.html)
- [inotify: monitoramento de eventos do sistema de arquivos](https://man7.org/linux/man-pages/man7/inotify.7.html)
- [Thinkst Canarytokens](https://github.com/thinkst/canarytokens)
- [Velociraptor: artefato Windows.Detection.Honeyfiles](https://docs.velociraptor.app/exchange/artifacts/pages/windows.detection.honeyfile)
