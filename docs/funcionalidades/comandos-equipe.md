---
description: "Comandos do Delfus para a equipe usar no meio de um problema no Discord: trancar canais, bloqueio do servidor, limpar mensagens, modo lento e tirar quem acabou de entrar."
---

# Comandos da equipe

Seis comandos para a equipe usar quando a confusão já começou: trancar um canal, trancar vários de uma vez, apagar mensagens, pôr modo lento e tirar do servidor quem acabou de entrar. Trava e modo lento com prazo voltam sozinhos ao que o canal tinha antes.

## Como funciona

Os comandos rodam no Discord, por quem tem a permissão certa. A resposta aparece só para quem rodou o comando. O que muda no canal (trava, modo lento) todo mundo vê.

### Trancar e destrancar um canal

O `/trancar` impede que @everyone envie mensagens, use tópicos e reaja no canal. Quem tem um cargo com permissão de enviar naquele canal continua falando, então a equipe segue conversando. Antes de trancar, o Delfus posta um aviso no canal dizendo quem trancou, até quando e o motivo, se você escreveu um.

O bot guarda como o canal estava antes. Ao destrancar, seja pelo `/destrancar` ou porque o prazo acabou, ele devolve exatamente aquilo. Se o canal já não deixava @everyone enviar antes, continua não deixando depois.

Trancar de novo um canal que o bot já trancou só troca o prazo. O estado guardado continua sendo o de antes da primeira trava.

!!! note "Trava feita à mão"
    Se o canal foi trancado à mão, ou a trava tem mais de 30 dias, o bot não sabe como ele estava antes. Nesse caso, o `/destrancar` põe enviar mensagens, enviar em tópicos, criar tópicos e reagir em neutro para @everyone, e avisa isso na resposta.

### Bloqueio de vários canais

O `/bloqueio` tranca de uma vez uma lista de canais que você monta antes, com calma:

1. Rode `/bloqueio canais` e escolha até 25 canais no seletor **Escolha os canais**.
2. Na hora do problema, rode `/bloqueio iniciar`. Todos os canais da lista trancam do mesmo jeito que no `/trancar`.
3. Quando passar, rode `/bloqueio encerrar`. Cada canal volta ao que era.

O `/bloqueio encerrar` só destranca os canais que o bot trancou. Um canal da lista que você tinha trancado à mão fica como está. Se algum canal da lista foi apagado, a resposta avisa para você revisar a lista.

### Limpar mensagens

O `/limpar` apaga as mensagens mais recentes do canal onde você rodou o comando, até 500 de uma vez. Dá para apagar só as de uma pessoa, só as que contêm um texto ou só as de bots, com anexo, com link ou com convite.

Mensagens fixadas nunca são apagadas. Mensagens com mais de 14 dias também não: o Discord não deixa apagar em massa. A resposta diz quantas foram apagadas e quantas ficaram, e por quê.

Num canal de ticket, o bot pergunta antes, com os botões **Apagar** e **Cancelar**: a transcrição só guarda o que estiver no canal quando o ticket fechar.

### Modo lento

O `/modo-lento` define quantos segundos cada pessoa espera entre uma mensagem e outra (0 desliga). Com uma duração, o canal volta sozinho ao modo lento de antes quando o prazo acaba. Sem duração, fica assim até alguém mudar.

O modo lento que [Golpes em imagem](anti-raid.md) liga quando várias contas são pegas ao mesmo tempo também volta sozinho ao valor de antes, depois de alguns minutos.

### Quem acabou de entrar

O `/recentes` lista quem entrou no servidor nos últimos minutos (10, se você não escolher), com a data de criação da conta e a hora em que entrou. Embaixo da lista ficam os botões **Expulsar todos** e **Banir todos**.

Ficam de fora da lista, e nunca são punidos por ela:

- bots;
- quem já tem algum cargo (você pode incluir essas pessoas com a opção `poupar-com-cargo` em "não");
- quem tem [cargo imune](moderacao.md#cargos-imunes);
- quem você ou o bot não podem punir pela hierarquia de cargos;
- quem já saiu.

Ao clicar em **Expulsar todos** ou **Banir todos**, o bot mostra quantas contas serão punidas e os primeiros nomes, e pede confirmação (**Banir todos** / **Expulsar todos** ou **Voltar**). No banimento, as mensagens que essas contas mandaram desde que entraram também somem. A lista vale por 10 minutos; depois disso, rode o comando de novo.

!!! warning "Banir em massa não tem desfazer"
    Confira a lista antes de confirmar. Para desfazer, só tirando o ban de cada conta.

## Comandos

No Discord em português, os comandos aparecem com os nomes abaixo. Em outro idioma, aparecem em inglês: `/lock`, `/unlock`, `/lockdown`, `/purge`, `/slowmode` e `/recent`.

| Comando | Opções | O que faz | Quem pode usar |
| --- | --- | --- | --- |
| `/trancar` | `canal`, `duracao`, `motivo` | Tranca o canal (o atual, se você não escolher outro). Com `duracao` (ex.: `30m`, `2h`, `1d`, até 28 dias), destranca sozinho. O motivo aparece no aviso do canal. | Gerenciar Canais |
| `/destrancar` | `canal` | Destranca e devolve as permissões de antes da trava. | Gerenciar Canais |
| `/bloqueio iniciar` | `duracao`, `motivo` | Tranca todos os canais da lista. Com duração, destranca tudo sozinho. | Gerenciar Servidor |
| `/bloqueio encerrar` | — | Destranca os canais da lista que o bot trancou. | Gerenciar Servidor |
| `/bloqueio canais` | — | Abre o seletor para escolher os canais da lista (até 25). | Gerenciar Servidor |
| `/limpar` | `quantidade` (obrigatória, 1 a 500), `usuario`, `contem`, `tipo` (`bots`, `anexos`, `links`, `convites`) | Apaga mensagens recentes deste canal que batem com o pedido. | Gerenciar Mensagens |
| `/modo-lento` | `tempo` (obrigatório, 0 a 21600 segundos), `canal`, `duracao` | Define o modo lento. Com duração, volta ao valor de antes. | Gerenciar Canais |
| `/recentes` | `minutos` (1 a 120, padrão 10), `poupar-com-cargo` (padrão: sim) | Lista quem entrou agora e oferece expulsar ou banir todos, com confirmação. | Banir Membros |

!!! note "Permissão por comando"
    A coluna "Quem pode usar" é a permissão padrão. O dono do servidor pode mudar quem vê cada comando em **Configurações do servidor > Integrações > Delfus**. No `/trancar`, `/destrancar` e `/modo-lento` com outro canal na opção, você também precisa de Gerenciar Canais naquele canal. Para expulsar todos pelo `/recentes`, você precisa de Expulsar Membros; para banir, de Banir Membros.

## Configuração

Estes comandos não têm tela no painel. A única coisa que se prepara antes é a lista do bloqueio, pelo `/bloqueio canais`.

Os cargos imunes, que o `/recentes` respeita, ficam em **Segurança e Moderação > Punições > Configuração**, no cartão **Equipe**. Veja [Moderação e punições](moderacao.md#cargos-imunes).

## Exemplos

!!! example "Briga num canal"
    Rode `/trancar duracao:15m motivo:esfriando os ânimos` no canal. Todo mundo vê o aviso, a equipe continua falando e, 15 minutos depois, o canal destranca sozinho e avisa.

!!! example "Ataque em vários canais ao mesmo tempo"
    Deixe pronta a lista com `/bloqueio canais` (bate-papo, mídia, memes). Quando o ataque começar, `/bloqueio iniciar duracao:1h`. Use `/recentes`, confira a lista e clique em **Banir todos**. Depois, `/bloqueio encerrar` e cada canal volta a ser como era.

!!! example "Limpar o rastro de um spammer"
    `/limpar quantidade:100 usuario:@Spammer` apaga as mensagens dele entre as mais recentes do canal, sem tocar nas dos outros. Para tirar só os convites que foram despejados, use `tipo:convites`.

!!! example "Chat rápido demais durante um evento"
    `/modo-lento tempo:10 duracao:1h`. Cada pessoa espera 10 segundos entre mensagens e, uma hora depois, o canal volta ao modo lento que tinha antes.

## Requisitos

O bot precisa destas permissões nos canais onde vai agir:

- **Gerenciar Canais** e **Gerenciar Permissões**: para trancar, destrancar e fazer o bloqueio.
- **Gerenciar Canais**: para o modo lento.
- **Ver Histórico de Mensagens** e **Gerenciar Mensagens**: para o `/limpar`.
- **Expulsar Membros** e/ou **Banir Membros**: para o `/recentes`, conforme o botão usado. O cargo do bot também precisa estar acima de quem ele vai punir.

O `/trancar` aceita canal de texto, de anúncios e fórum. O `/modo-lento` aceita canal de texto, fórum, voz, palco e tópico.

## O que o Delfus não faz

- Não apaga mensagens fixadas nem mensagens com mais de 14 dias.
- Não tranca canais de voz.
- Não pune pelo `/recentes` quem tem cargo, quem é imune, bots, nem quem está acima de você ou do bot.
- Não destranca sozinho uma trava sem prazo: ela fica até alguém rodar `/destrancar` ou `/bloqueio encerrar`.

## Perguntas frequentes

### A equipe consegue falar no canal trancado?
Consegue, se o cargo dela tiver permissão de enviar mensagens naquele canal. A trava muda só a permissão de @everyone.

### Tranquei um canal à mão. O `/destrancar` funciona?
Funciona, mas o bot não sabe como o canal estava antes. Ele põe as permissões de @everyone em neutro e avisa isso na resposta. Confira o canal depois.

### Por que o `/limpar` apagou menos do que pedi?
Ele não apaga fixadas nem mensagens com mais de 14 dias, e com filtro só apaga o que bate com o pedido. A resposta diz quantas ficaram e o motivo.

### O `/recentes` mostra quem entrou antes de o bot chegar?
Não. Ele lista quem entrou enquanto o Delfus estava no servidor.

### Usar o `/recentes` para banir muita gente dispara o anti-nuke?
Pode. Um lote pequeno conta como uma ação só do moderador, mas num lote grande cada pessoa banida ou expulsa conta para o [Anti-nuke](equipe-invadida.md). Se a confirmação passaria do limite, o Delfus avisa antes de você clicar, dizendo o que a proteção faria. Para não disparar, peça ao dono para confirmar ou para pôr você na lista de confiança. Enquanto o servidor está em modo raid, quem entrou na onda não conta.

!!! tip "Dica"
    Monte a lista do `/bloqueio canais` hoje, num dia calmo. No meio de um ataque, um `/bloqueio iniciar` resolve em segundos o que levaria minutos canal por canal.

Veja também: [Moderação e punições](moderacao.md), [Modo raid](modo-raid.md), [Anti-raid](anti-raid.md), [Anti-nuke](equipe-invadida.md).
