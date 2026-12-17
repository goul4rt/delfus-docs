---
description: "Tickets do Delfus no Discord: painel de abertura, atendimento da equipe, registro das transcrições em canal ou tópico privado e pedido de fechamento que trava o chat até o membro responder."
---

# Tickets

Atendimento privado entre um membro e a equipe, dentro do seu servidor Discord. O membro clica num botão, o Delfus abre um espaço só para ele e para quem atende, e no fim guarda o resumo e a transcrição da conversa no registro que você escolher, que pode ser um tópico privado.

## Como funciona

### Abrir um ticket

Você publica um **painel de tickets**: uma mensagem com um botão para cada tipo de atendimento (suporte, denúncia, parceria...). O membro clica, responde às perguntas daquele tipo, se houver, e o ticket abre.

Cada tipo de atendimento escolhe **onde o ticket acontece**:

- **Thread privada:** um tópico privado num canal que você escolhe.
- **Canal fechado:** um canal novo, que só quem abriu e a equipe enxergam.
- **Fórum:** uma postagem num canal de fórum.

O membro também pode abrir pelo comando `/ticket abrir`, e a equipe pode abrir um ticket para alguém clicando com o botão direito na pessoa, em **Apps › Abrir ticket para**.

### Atender e fechar

Dentro do ticket, a equipe usa o botão **Painel da staff**, que mostra as ações: **Assumir**, **Nota interna**, **Adicionar membro**, **Pedir fechamento**, **Fechar** e outras. Você liga e desliga cada ação no painel web.

Ao fechar, o Delfus manda para o **registro** um resumo do atendimento e a transcrição da conversa, e pode mandar a conversa no privado de quem abriu, se você ligar essa opção.

### Registro em canal ou em tópico

O registro é o lugar onde cai o resumo e a transcrição de cada ticket fechado. Pode ser um canal de texto ou um **tópico**, inclusive **privado**.

Um tópico privado deixa as transcrições só para a equipe, sem você precisar criar um canal novo e acertar permissões. Para o Delfus escrever num tópico privado, ele precisa estar dentro do tópico: mencione `@Delfus` numa mensagem lá dentro.

Ao escolher o destino, a tela confere na hora se o Delfus consegue escrever nele:

- Deu certo: aparece **"O Delfus consegue escrever neste tópico."** (ou "neste canal").
- Não vai dar: aparece **"Não vai funcionar:"** com o motivo e como resolver. Por exemplo: o Delfus não está no tópico privado, o tópico está trancado, ou falta a permissão de enviar mensagens em tópicos.
- Tópico público: a tela avisa que qualquer pessoa que vê o canal lê as transcrições. Para só a equipe ler, escolha um tópico privado.

O Discord arquiva tópicos parados. Se o tópico do registro estiver arquivado na hora de fechar um ticket, o Delfus reabre o tópico e entrega a transcrição. Na lista do painel, um tópico arquivado aparece com **(arquivado)**.

!!! warning "Quando o registro não pode ser gravado"
    Se o tópico ou canal do registro foi apagado, está trancado ou o Delfus perdeu a permissão, ele não fica calado. A equipe recebe o aviso **"A transcrição do ticket #N não foi registrada"**, com o destino, o motivo e onde ajustar. O aviso vai para o **Canal de avisos** dos tickets. Sem ele, vai por mensagem direta para o dono do servidor. Para não lotar o canal, sai no máximo um aviso desses a cada 6 horas por servidor.

    O mesmo vale para os outros avisos que usam o registro, como o de ticket aberto e o de ticket sem resposta: se não chegarem, a equipe recebe "Um aviso de ticket não chegou ao registro".

### Pedir fechamento

Quando o problema parece resolvido, quem atende usa **Pedir fechamento**. O Delfus pergunta a quem abriu se pode fechar, com dois botões: **Pode fechar** e **Ainda preciso de ajuda**. Sem resposta no prazo, o ticket fecha sozinho.

Enquanto o pedido está aberto, quem abriu o ticket responde **pelos botões**, não pelo chat. Assim, um "obrigado" solto não reabre o atendimento sem querer. Como isso acontece depende de onde o ticket está:

- **Ticket em canal fechado:** o Delfus tira de quem abriu a permissão de escrever no canal. A pessoa continua vendo a conversa e clicando nos botões. O aviso do pedido diz: "Até você responder, o chat fica travado para você: use os botões abaixo."
- **Ticket em thread privada ou fórum:** o Discord não deixa travar uma pessoa só num tópico. Então, se o Delfus tem a permissão **Gerenciar mensagens**, ele apaga a mensagem que a pessoa escrever e lembra dos botões. O lembrete sai no máximo uma vez a cada 5 minutos; as mensagens seguintes nesse intervalo só somem. Mensagem apagada não entra na transcrição.
- **Sem a permissão necessária:** vale o jeito antigo. A pessoa escreve normalmente, e a resposta dela no chat cancela o pedido.

A trava sai assim que:

- quem abriu clica em **Ainda preciso de ajuda**: volta a escrever como antes, e a equipe é chamada;
- a equipe clica em **Cancelar pedido** (o mesmo botão, agora com outro nome);
- o ticket fecha, por **Pode fechar** ou pelo prazo.

Ao destravar, o Delfus devolve exatamente a permissão que a pessoa tinha antes no canal.

!!! note "Só quem abriu fica travado"
    A equipe, o membro denunciado e quem foi adicionado ao ticket continuam escrevendo normalmente. O pedido é para quem abriu, então só essa pessoa responde pelos botões.

## Comandos

| Comando | O que faz |
| --- | --- |
| `/ticket abrir` | Abre um ticket. Opção `categoria` para escolher o tipo de atendimento. |
| `/ticket fechar` | Fecha o ticket em que você está. |
| `/ticket painel` | Central de tickets no Discord: ligar, equipe, IA e postar o painel. Pede Gerenciar Servidor. |
| `/ticket stats` | Números do atendimento, para a equipe. |
| `/ticket exportar` | Exporta a transcrição de um ticket pelo `numero`. Para a equipe. |
| `/ticket revisar` | Revisa um atendimento fechado pelo `numero`. Para a gestão. |
| `/ticket bloquear` | Impede um membro de abrir tickets, com `motivo` (o membro vê) e `dias` (vazio = permanente). Pede Moderar membros. |
| `/ticket desbloquear` | Volta a permitir que um membro abra tickets. |
| `/ticket bloqueados` | Lista quem está bloqueado de abrir tickets. |
| `/ticket meus-dados` | Mostra ao membro os tickets dele no servidor e como pedir exclusão. |
| `/ticket anonimizar` | Desvincula o nome do membro dos tickets dele no servidor. |

## Configuração

No [Dashboard](https://admin.delfus.app), vá em **Segurança e Moderação › Tickets**. A seção tem as abas **Tickets** (a lista), **Painel**, **Mensagem do ticket**, **Indicadores** e **Configuração**. Se preferir começar rápido, o botão **Abrir assistente** faz algumas perguntas e monta a configuração para você.

Em **Configuração**, o essencial:

1. **Módulo e equipe:** ligue os tickets e escolha os **Cargos da equipe** (vazio usa os cargos da Equipe do Delfus) e os **Cargos da gestão**.
2. **Canais:** em **Canal ou tópico de registro**, escolha onde cai o resumo e a transcrição. Confira a mensagem embaixo do campo: ela diz se o Delfus consegue escrever ali. Em **Canal de avisos**, escolha onde a equipe recebe ticket aberto, sem resposta, lembretes e permissão faltando (vazio usa o registro).
3. **Ao fechar:** decida se o ticket é apagado do Discord ao fechar e se a conversa vai no privado de quem abriu.
4. **Fechamento** (nas configurações avançadas): ajuste o **Prazo do "pedir fechamento" (horas)**, de 1 a 720. Sem resposta do membro nesse prazo, o ticket fecha sozinho.

Na aba **Painel**, você monta os tipos de atendimento (nome, emoji, perguntas, onde o ticket acontece) e publica a mensagem com os botões. Na aba **Mensagem do ticket**, você edita o que aparece quando um ticket abre e quais botões a equipe vê, incluindo **Pedir fechamento**.

!!! tip "Registro num tópico privado, passo a passo"
    1. No Discord, crie um tópico privado num canal da equipe (ex.: "transcrições").
    2. Dentro do tópico, mencione `@Delfus` numa mensagem. Isso põe o bot no tópico.
    3. No painel, em **Tickets › Configuração › Canais**, abra **Canal ou tópico de registro** e escolha o tópico. Ele aparece como `canal › tópico`.
    4. Confira se apareceu "O Delfus consegue escrever neste tópico." e salve.

## Exemplos

!!! example "Transcrições longe dos membros"
    Seu canal de logs é visto por moderadores em treinamento, e você quer as transcrições só para a gestão. Crie um tópico privado, adicione só a gestão e o Delfus, e escolha esse tópico como registro. Cada ticket fechado cai ali, com o resumo e os arquivos da conversa.

!!! example "O \"obrigado\" que não reabre o ticket"
    O atendente resolve a dúvida e clica em **Pedir fechamento**. O membro tenta escrever "valeu!" no ticket de canal, mas o chat está travado para ele. Ele clica em **Pode fechar** e o ticket fecha com a transcrição no registro. Se ainda tivesse dúvida, clicaria em **Ainda preciso de ajuda** e voltaria a escrever.

!!! example "Registro apagado sem querer"
    Alguém apaga o tópico do registro. No próximo fechamento, a equipe recebe no Canal de avisos "A transcrição do ticket #N não foi registrada", com o motivo. Você escolhe outro destino no painel e os próximos tickets voltam a ser registrados.

## Requisitos

O que o Delfus precisa no Discord depende de onde o ticket acontece:

- **Canal fechado:** **Ver canal**, **Gerenciar canais** e **Gerenciar cargos** (para criar o canal e ajustar quem vê e quem escreve; a trava do pedido de fechamento usa essas permissões).
- **Thread privada:** **Ver canal**, **Criar tópicos privados**, **Enviar mensagens em tópicos** e **Gerenciar tópicos** no canal onde a thread nasce.
- **Fórum:** **Ver canal**, **Enviar mensagens**, **Enviar mensagens em tópicos** e **Gerenciar tópicos** no fórum.
- **Pedir fechamento em thread ou fórum:** **Gerenciar mensagens**, para apagar a mensagem de quem abriu enquanto o pedido está aberto.
- **Registro:** **Ver canal** e **Enviar mensagens** no canal. Num tópico, **Enviar mensagens em tópicos**; se for privado, o Delfus precisa estar dentro dele; se for trancado, precisa de **Gerenciar tópicos**.

## Perguntas frequentes

### Meu tópico privado não aparece como opção que funciona. Por quê?
O Delfus só escreve num tópico privado se estiver dentro dele. Mencione `@Delfus` numa mensagem no tópico e escolha de novo no painel.

### Posso usar um tópico de ticket como registro?
Não. Tópicos que são tickets nem aparecem na lista, para as transcrições não vazarem para o membro daquele ticket.

### O tópico do registro arquivou sozinho. Perdi transcrições?
Não. Ao fechar um ticket, o Delfus reabre o tópico arquivado e entrega a transcrição. Se ele não conseguir reabrir, a equipe recebe o aviso de registro não gravado.

### Testei o pedido de fechamento com a minha conta e consegui escrever. Está quebrado?
Não. O Discord nunca impede o dono do servidor nem quem tem Administrador de escrever. Para essas contas, uma mensagem no chat cancela o pedido, como antes. Para testar a trava, use uma conta comum.

### O membro ficou sem escrever depois do pedido. Como libero?
Clique em **Cancelar pedido** no Painel da staff ou peça para ele clicar em **Ainda preciso de ajuda**. Fechar ou reabrir o ticket também libera.

!!! tip "Dica"
    Deixe um **Canal de avisos** separado do registro. É por ali que chegam os avisos de ticket sem resposta e de registro quebrado, e eles não se perdem no meio das transcrições.

Veja também: [Gestão de equipe](equipe.md), [Moderação e punições](moderacao.md), [Comandos da equipe](comandos-equipe.md), [Formulários](formularios.md) (abrem um ticket com as respostas, na aprovação ou ao enviar).
