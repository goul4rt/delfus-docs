---
description: "Formulários do Delfus para Discord: um botão abre uma janela com perguntas, as respostas chegam num canal ou fórum da equipe, que aprova, recusa ou pede mais informações. O Delfus não guarda as respostas."
---

# Formulários

Um formulário é uma janela com perguntas que abre no Discord quando alguém clica num botão. A pessoa responde ali mesmo, sem escrever solto no chat, e as respostas chegam organizadas num canal ou fórum da equipe. Se você quiser, a equipe aprova, recusa ou pede mais informações na própria mensagem, e o Delfus dá um cargo ou abre um ticket sozinho.

Serve, por exemplo, para:

- **Candidatura à equipe:** idade, experiência, horários e por que a pessoa quer entrar.
- **Denúncia:** quem, onde, o que aconteceu e um print.
- **Inscrição em evento:** nick no jogo, time e horário, com data para fechar.
- **Pedido de parceria:** link do servidor, número de membros e o que a pessoa propõe.

Fica no [Dashboard](https://admin.delfus.app), em **Formulários**. Para aparecer no Discord, o formulário precisa de um botão ou menu numa mensagem: a janela **Publicar formulário** cria um na hora, ou você liga a um painel em **Mensagens & cargos**.

## Como funciona

1. Você cria o formulário no painel: as perguntas, o canal que recebe as respostas e quem pode responder.
2. Você publica um botão que abre o formulário: pela janela **Publicar formulário**, que abre logo depois de criar, ou numa mensagem com botões, com a ação **Abrir formulário**.
3. Alguém clica no botão. O Delfus confere se a pessoa pode responder agora e abre a janela com as perguntas.
4. A pessoa envia. As respostas chegam no canal da equipe, com quem enviou e a hora, e a pessoa recebe uma mensagem de confirmação que só ela vê.

Se algo der errado no envio (o formulário mudou, fechou ou o canal sumiu), a pessoa não perde o que escreveu: o Delfus mostra as respostas de volta para ela, só para ela.

## Criar um formulário

Abra o [Dashboard](https://admin.delfus.app), vá em **Formulários** e clique em **Novo formulário**. Quantos formulários o servidor pode ter depende do plano.

A janela **Novo formulário** abre a galeria: **Em branco**, para começar do zero, ou um dos modelos com as perguntas prontas (**Sugestões**, **Inscrição em evento**, **Avaliação do servidor**, **Pedido de parceria**, **Recrutamento**, **Aviso de ausência**, **Denúncia**, **Reportar problema**, **Verificação de entrada** e **Pedido de cargo**). Use **Buscar modelo** para filtrar. Os modelos que dão ou exigem um cargo perguntam qual antes de abrir o editor (**Usar este modelo**). Nada é salvo antes de você revisar.

No alto do editor ficam o **Nome (só a equipe vê)**, para você achar o formulário na lista (como "Inscrição na staff de dezembro"), e o botão **Salvar formulário**. O resto se divide em três passos:

1. **Perguntas:** o **Título da janela**, que aparece no alto da janela que abre no Discord (até 45 caracteres), e os **Campos**. Clique em **Adicionar campo** e escolha o tipo no menu, que tem uma busca (**Filtrar tipos…**): o campo já é criado. Cada campo tem a **Pergunta**, uma **Explicação embaixo da pergunta (opcional)** e, na maioria dos tipos, a chave **Obrigatória**. Ao lado, a **Prévia da janela** mostra como a janela vai ficar.
2. **Respostas:** para onde vão as respostas, quem é marcado, a mensagem para quem enviou, a [revisão pela equipe](#revisao-pela-equipe) e as [ações automáticas](#acoes-automaticas). A **Prévia do que chega** mostra a mensagem que a equipe vai receber.
3. **Ajustes:** **Ligado (desligado, os botões avisam que o formulário está desligado)**, [quem responde e quando](#quem-responde-e-quando) e os [limites de envio](#limites-de-envio), com a **Prévia dos avisos**.

Ao salvar um formulário novo, a janela **Publicar formulário** abre sozinha, para ele ganhar um botão (veja [Ligar a um botão ou menu](#ligar-a-um-botao-ou-menu)).

### Tipos de campo

Cada janela tem **até 5 campos**, contando o texto de instrução, e pelo menos uma pergunta.

| Tipo | O que a pessoa faz |
| --- | --- |
| **Resposta curta** | Escreve uma linha, como um nome ou uma idade. |
| **Parágrafo** | Escreve uma resposta longa, em várias linhas. |
| **Lista de opções** | Escolhe numa lista (até 25 opções). |
| **Escolha única** | Marca uma opção só, entre 2 e 10. |
| **Caixas de seleção** | Marca várias opções (até 10). |
| **Caixa de confirmação** | Sim ou não, como "Li as regras". |
| **Pessoas do servidor** | Escolhe membros do servidor. |
| **Cargos** | Escolhe cargos do servidor. |
| **Pessoas ou cargos** | Escolhe membros ou cargos. |
| **Canais** | Escolhe canais do servidor. |
| **Arquivo** | Envia prints ou outros arquivos (até 10). |
| **Texto de instrução** | Não é pergunta: é um aviso dentro da janela, como "Leia as regras antes de responder". |

No menu do **Adicionar campo**, os tipos ficam em grupos: **Texto**, **Escolhas**, **Menus de seleção**, **Envios** e **Só para ler**. Pessoas, cargos e canais escolhidos aparecem na resposta sem marcar ninguém.

### A lista de formulários

Cada formulário aparece num cartão com o título da janela, o canal das respostas, o número de campos e quantos botões o abrem (**Nenhum botão**, **1 botão**...). No cartão você liga e desliga (**Ligado**), **Publicar**, **Editar**, **Duplicar** (a cópia nasce desligada) e **Excluir**.

Se duas pessoas da equipe editam o mesmo formulário ao mesmo tempo, quem salva por último recebe um aviso, e nada do que a outra fez se perde.

### O modelo de recrutamento

Na galeria do **Novo formulário**, o cartão **Recrutamento** monta uma candidatura a uma equipe do servidor, com revisão e o cargo ao aprovar. Ele abre uma janela própria, **Modelo: Recrutamento da equipe**, que pergunta quatro coisas:

1. **Nome da equipe**, como "Moderação". O título da janela no Discord vira "Candidatura: Moderação". Se passar de 45 caracteres, ele é cortado, e a janela avisa.
2. **Como a candidatura é aprovada:**
    - **Direto: dar o cargo da equipe**, que pede o **Cargo da equipe**;
    - **Com entrevista: abrir um ticket**, que pede a **Categoria do ticket de entrevista**. Ao aprovar, abre um ticket com as respostas para a conversa, e o cargo você dá depois, à mão. Sem [tickets](tickets.md) configurados, essa opção fica indisponível.
3. **Quem decide (opcional):** os cargos que revisam as candidaturas. Sem nenhum, só quem tem Gerenciar Servidor decide.
4. **Para onde vão as candidaturas:** **Canal** ou **Fórum**. Um destino por equipe, para só a equipe ver.

Clique em **Montar formulário**. O editor abre com o formulário montado:

- cinco perguntas: "Você tem 16 anos ou mais?" (Sim ou Não, sem precisar dizer a idade), "Quando você costuma estar on-line?" (Manhã, Tarde, Noite, Madrugada), "Já participou de alguma equipe?", "Por que quer entrar na equipe ...?" e "Um amigo quebra uma regra. O que você faz?";
- **Cada pessoa responde uma vez só** ligado;
- revisão ligada, com **Avisar a pessoa por DM**, e os cargos de quem decide marcados quando chega uma candidatura;
- ao aprovar, o cargo da equipe ou o ticket de entrevista, conforme o que você escolheu; ao recusar, nada;
- a mensagem para quem enviou: "Recebemos sua candidatura para a equipe ... A resposta chega por DM, então deixe a DM do servidor aberta."

O modelo não pede arquivo, nome real, contato nem data de nascimento.

**O formulário nasce desligado e nada é salvo antes de você clicar em Salvar formulário.** Revise as perguntas (todas são editáveis), preencha **Fecha em**, no passo **Ajustes**, se as inscrições têm data para fechar, ligue e salve. Depois, publique o formulário num botão. O passo a passo completo, com a mensagem de cada equipe e o menu de entrada, está em [Como montar um recrutamento](recrutamento.md).

## Ligar a um botão ou menu

O formulário só aparece no Discord quando um botão ou opção de menu o abre.

Pela janela **Publicar formulário**, que abre sozinha ao criar um formulário e pelo botão **Publicar** do cartão, há três caminhos:

- **Painel novo:** abre o editor de **Mensagens & cargos** já com um botão que abre o formulário.
- **Pôr num painel existente:** leva a **Mensagens & cargos**, para você pôr o botão numa mensagem que já existe (passos abaixo).
- **Publicar rápido:** escreva o **Texto da mensagem** e o **Texto do botão**, escolha o **Canal** e clique em **Postar**. A mensagem com o botão sai na hora e fica salva em **Mensagens & cargos**.

Para pôr o botão numa mensagem pelo editor:

1. No [Dashboard](https://admin.delfus.app), vá em **Mensagens & cargos** e abra a mensagem (ou crie uma).
2. Na seção **Botões com ação**, adicione um **Botão** ou um **Menu**.
3. Em **Tipo de ação**, escolha **Abrir formulário**.
4. Em **Formulário que abre**, escolha o formulário. Ainda não tem nenhum? Use **Criar formulário (abre em outra aba)**.
5. Salve e publique o painel num canal.

Vários botões podem abrir o mesmo formulário. As perguntas, o canal das respostas e os limites ficam no próprio formulário: mudou o formulário, todos os botões passam a abrir a versão nova. Veja mais sobre botões em [Mensagens e embeds](mensagens.md#botoes-com-acao).

## Para onde vão as respostas

Em **Para onde vão as respostas**, escolha entre **Canal** e **Fórum**:

- **Canal:** cada envio vira uma mensagem no canal escolhido.
- **Fórum:** cada envio abre um post no fórum, com o título do formulário e o nome de quem enviou. Você pode marcar até 5 tags para esses posts (até 4, se usar [tags que mudam com a decisão](#tags-que-mudam-com-a-decisao)). Se o fórum exige tag, marque pelo menos uma. Se o fórum ainda não tem tags, a tela avisa: crie as tags no Discord, em **Editar canal › Tags**, e elas aparecem no formulário.

A mensagem traz "Enviado por" com a pessoa e a hora, e uma linha para cada pergunta com a resposta. Resposta muito longa chega cortada, e o texto completo vai num arquivo `respostas.txt` anexado. Os arquivos enviados pela pessoa vão como anexo; os grandes demais vão como link do Discord, que expira depois de um tempo.

!!! warning "Use um canal privado da equipe"
    As respostas podem ter dados pessoais. Se o canal escolhido é visto por todo mundo do servidor, o editor avisa: "Todo mundo do servidor vê este canal: as respostas (que podem ter dados pessoais) ficam à vista de todos. Prefira um canal só da equipe. No Discord, tire Ver canal de @everyone nesse canal e dê a permissão à equipe e ao Delfus."

Mais duas opções:

- **Marcar estes cargos quando chegar um envio (opcional):** até 5 cargos da equipe, marcados no máximo uma vez a cada 5 minutos. Os outros envios desse intervalo chegam sem marcar ninguém.
- **Mensagem para quem enviou (opcional):** o texto que a pessoa vê depois de enviar. Em branco, o Delfus manda "Recebemos suas respostas. Obrigado!", no idioma do servidor.

## Quem responde e quando

Em **Quem responde e quando**:

- **Cada pessoa responde uma vez só:** quem já respondeu lê "Você já respondeu este formulário" ao clicar.
- **Abre em (opcional)** e **Fecha em (opcional):** antes de abrir, o botão avisa que o formulário ainda não abriu; depois de fechar, que já fechou.
- **Fecha com quantas respostas (opcional):** depois desse número, o formulário para de aceitar envios.
- **Só quem tem um destes cargos pode responder (opcional):** até 10 cargos. Basta ter um deles. Em branco, todo mundo pode.

O Delfus lembra quem já respondeu por cerca de 13 meses. "Uma vez só" e "fecha com quantas respostas" são feitos com cuidado, mas não são à prova de falha: se a memória temporária do Delfus cair, alguém pode conseguir responder de novo e a contagem pode passar um pouco. As respostas repetidas aparecem no canal, e a equipe vê.

### Limites de envio

Todo formulário tem limites, mesmo com os campos em branco. Em **Limites de envio**:

| Limite | Padrão | Pode ir de |
| --- | --- | --- |
| **Por pessoa, por dia** | 5 | 1 a 50 |
| **Todo mundo, por minuto** | 10 | 1 a 60 |
| **Todo mundo, por dia** | 200 | 1 a 2.000 |

Além disso, cada pessoa espera um minuto entre dois envios. Quando o limite de todo mundo é atingido, ninguém responde até o minuto ou o dia virar, e o dono do servidor recebe um aviso por mensagem direta (uma vez por dia), sugerindo aumentar o limite se o movimento é real ou desligar o formulário se parece ataque. O dia vira à meia-noite UTC, 21h no horário de Brasília.

## Revisão pela equipe

Ligue **Revisar cada resposta (Aprovar, Recusar, Pedir mais informações)** para a equipe decidir cada envio na própria mensagem das respostas. Ela ganha três botões:

- **Aprovar:** abre uma janela com **Motivo (opcional)**. A mensagem troca os botões por "**Aprovado** por @pessoa · data", com o motivo.
- **Recusar:** igual, com "**Recusado** por @pessoa · data".
- **Pedir mais informações:** abre a janela **O que falta saber?**, obrigatória. A pergunta entra na mensagem, com "**Mais informações pedidas** por @pessoa · data", e os botões continuam lá para a decisão depois.

**Quem pode decidir:** os cargos que você escolher (até 10). Quem tem **Gerenciar Servidor** também decide. Sem nenhum cargo escolhido, só quem tem Gerenciar Servidor decide: é o que basta quando o dono revisa sozinho. Ninguém decide a própria resposta: quem enviou lê "Você não pode decidir a própria resposta. Outra pessoa da equipe decide." A exceção é o dono do servidor.

**Avisar a pessoa por DM** (vem ligado): quem enviou recebe por mensagem direta a decisão e o motivo, ou a pergunta da equipe. A DM avisa que não é lida: a pessoa responde à equipe pelo servidor. Por isso, ao pedir mais informações, diga na pergunta onde a pessoa deve responder (um canal, um ticket). Se o formulário abre um ticket ao enviar, a DM da pergunta já termina com o link do ticket da pessoa. Se a DM da pessoa está fechada, nada quebra; só quem decidiu fica sabendo que o aviso não chegou.

Toda aprovação ou recusa é de uma pessoa da equipe. O Delfus não decide sozinho.

### Tags que mudam com a decisão

Com o destino em **Fórum** e a revisão ligada, o post pode mostrar em que pé está a decisão. Em **Tags que mudam com a decisão**, escolha tags do fórum para:

- **Tag enquanto aguarda decisão:** o post já nasce com ela.
- **Tag ao aprovar:** ao aprovar, o Delfus tira a tag de aguardando e põe esta.
- **Tag ao recusar:** o mesmo, ao recusar.

Cada uma é opcional (**Nenhuma**). As três precisam ser diferentes entre si e diferentes das tags que todo post leva. Com alguma tag de decisão escolhida, as tags fixas do post vão até 4, porque o Discord aceita no máximo 5 tags por post. **Pedir mais informações** não mexe em tag.

Para achar no fórum o que falta decidir, filtre pela tag de aguardando.

As tags vêm do próprio fórum: crie-as no Discord, em **Editar canal › Tags**, antes de escolher.

## Ações automáticas

Em **Ações automáticas**, o Delfus faz algo sozinho em três momentos:

- **Quando alguém envia**;
- **Quando aprovar** e **Quando recusar** (só com a revisão ligada).

Cada momento aceita até 5 ações:

- **Dar cargo** a quem enviou.
- **Tirar cargo** de quem enviou.
- **Abrir ticket** na categoria que você escolher. O ticket abre com as respostas e um link para a mensagem original (os arquivos ficam na mensagem original). Veja [Tickets](tickets.md).

Regras:

- **Um envio abre no máximo um ticket.** Não dá para abrir ticket ao enviar e também na decisão.
- O mesmo momento não pode dar e tirar o mesmo cargo.
- Ao salvar, o painel só deixa escolher um cargo que **você** pode dar. Cargo de integração (de outro bot) não aparece.
- Sem tickets configurados, **Abrir ticket** fica indisponível, com o atalho **Configurar tickets para abrir ticket**.
- Desligar a revisão tira as ações de **Quando aprovar** e **Quando recusar**.

Cada ação feita aparece na mensagem ("Cargo @Equipe dado.", "Ticket aberto: #..."). Se uma ação não der certo, por exemplo o cargo está acima do cargo do Delfus ou a pessoa saiu do servidor, a mensagem diz o que faltou e por quê. Nas ações de quando alguém envia, a pessoa recebe a confirmação de sempre e, se o ticket abriu, o link dele.

As ações de quando alguém envia são regras fixas: elas não leem as respostas.

## Testar o seu formulário

Quem tem **Gerenciar Servidor** consegue abrir e enviar o formulário para testar, mesmo quando um membro comum seria barrado:

- depois de já ter respondido, com **Cada pessoa responde uma vez só** ligado;
- antes de **Abre em** ou depois de **Fecha em**;
- com o número de **Fecha com quantas respostas** atingido;
- antes de passar o minuto entre dois envios.

Esses envios saem no canal com a linha "Teste da equipe" e **não contam** para "uma vez só" nem para o número máximo de respostas. Depois do teste, você mesmo ainda pode responder de verdade.

Quando nada disso barraria, o envio de quem tem Gerenciar Servidor é um envio comum: conta como qualquer outro.

O teste não passa por cima de tudo:

- os cargos exigidos em **Só quem tem um destes cargos pode responder** e a restrição de cargos do botão continuam valendo;
- os limites **Por pessoa, por dia**, **Todo mundo, por minuto** e **Todo mundo, por dia** valem para todo mundo, inclusive para quem testa;
- o envio de teste marca os cargos de **Marcar estes cargos quando chegar um envio** como um envio comum.

O envio de teste passa pelo fluxo inteiro: chega com os botões de **Aprovar**, **Recusar** e **Pedir mais informações** e dispara as ações automáticas (cargo e ticket). É assim que você confere, com uma conta só, se a revisão e as ações estão do jeito que queria. Depois, apague a mensagem do teste e desfaça o que as ações fizeram, se for o caso.

!!! tip "Dica"
    Depois de editar um formulário, clique no botão do Discord e envie uma resposta de teste. Assim você vê a janela e a mensagem das respostas como a equipe vai ver.

## Privacidade: o que o Delfus guarda

**O Delfus não guarda as respostas, os arquivos nem as decisões da equipe.** Tudo fica só nas mensagens do Discord:

- as respostas e os arquivos, na mensagem do canal ou no post do fórum;
- a decisão, quem decidiu e o motivo, na mesma mensagem e na DM de quem enviou;
- no ticket aberto por uma ação, as respostas entram como mensagens do ticket.

Na prática:

- **Apagar a mensagem apaga o registro.** Não existe cópia em outro lugar para recuperar.
- **Não há lista nem exportação de respostas no painel.** A tela **Formulários** mostra os formulários, não as respostas.
- O que o Delfus guarda são contadores, para os limites, e, nos formulários com **Cada pessoa responde uma vez só**, a marca de que aquela pessoa já respondeu, sem o conteúdo.

Por isso, escolha bem o canal das respostas: quem vê o canal vê as respostas.

## Exemplos

!!! example "Candidatura à equipe com revisão"
    Crie "Vaga na equipe" com idade, experiência (parágrafo), horários (caixas de seleção) e um print do perfil (arquivo). Mande para um fórum privado da staff, ligue a revisão com o cargo "Admin" e, em **Quando aprovar**, **Dar cargo** "Moderador em teste" e **Abrir ticket** na categoria "Entrevista". Ligue **Cada pessoa responde uma vez só** e **Fecha em** no fim do mês. Cada candidatura vira um post; o admin aprova, a pessoa ganha o cargo, recebe a DM e o ticket da entrevista já abre com as respostas. Para montar isso mais rápido, use o modelo **Recrutamento da equipe** e siga [Como montar um recrutamento](recrutamento.md).

!!! example "Denúncia"
    Crie "Denúncia" com **Pessoas do servidor** (quem), **Canais** (onde), **Parágrafo** (o que aconteceu) e **Arquivo** (print). Mande para o canal privado da moderação e marque o cargo "Moderação" em **Marcar estes cargos quando chegar um envio**. Num painel de regras, adicione um botão "Denunciar" com **Abrir formulário**.

!!! example "Inscrição em evento"
    Crie "Campeonato de sábado" com nick, time (lista de opções) e uma **Caixa de confirmação** "Li o regulamento". Ponha **Fecha em** na sexta à noite e **Fecha com quantas respostas** em 32. Quem tenta depois lê que o formulário já fechou.

## Requisitos

O Delfus precisa, no canal ou fórum das respostas:

- **Ver canal** e **Enviar mensagens**. No fórum, também **Enviar mensagens em tópicos**.
- **Anexar arquivos:** sem ela, os arquivos vão só como link do Discord, que expira, e respostas longas chegam cortadas.
- **Gerenciar tópicos**, no fórum, para usar tag moderada e reabrir post arquivado.

E, conforme o que você ligar:

- **Gerenciar cargos**, com o cargo do Delfus acima dos cargos que ele dá ou tira, para as ações de cargo.
- **Mencionar @everyone, @here e todos os cargos**, para marcar um cargo que não pode ser mencionado por todos.
- [Tickets](tickets.md) configurados, para a ação **Abrir ticket**.

Para criar e editar formulários no painel, é preciso ter **Gerenciar Servidor** no servidor.

## Problemas comuns

### O botão diz "Este formulário não existe mais"
O formulário que o botão abria foi excluído. Edite a mensagem em **Mensagens & cargos**: o editor avisa "O formulário que este botão abria foi excluído." Escolha outro formulário e publique de novo. Para pausar um formulário sem quebrar os botões, desligue em vez de excluir. Antes de excluir, o painel diz quantos botões abrem aquele formulário.

### O botão diz "Este formulário está desligado no momento"
O formulário está com **Ligado** desligado na lista de **Formulários**. Ligue de novo. O editor do botão também avisa: "Este formulário está desligado: quem clicar vai ler que ele está fechado."

### As respostas chegam sem os arquivos, só com link
Falta ao Delfus a permissão **Anexar arquivos** no canal das respostas. O dono do servidor recebe um aviso por mensagem direta (uma vez por dia). Dê a permissão ao Delfus nesse canal.

### As respostas não chegam no fórum
Se o fórum exige tag, o post precisa de uma. Abra o formulário e marque pelo menos uma tag do fórum. Tag moderada só funciona se o Delfus tiver **Gerenciar tópicos**. Enquanto isso, quem envia recebe as respostas de volta e o dono do servidor recebe um aviso por mensagem direta.

### A pessoa não recebeu a DM da decisão
Ela está com as mensagens diretas fechadas para o Delfus. A decisão fica registrada na mensagem das respostas do mesmo jeito, e quem decidiu vê o aviso "A pessoa está com a DM fechada para o bot e não recebeu o aviso." Avise a pessoa de outro jeito, se precisar.

### O canal das respostas foi apagado
Quem envia lê que as respostas não foram entregues, e recebe o que escreveu de volta. O dono do servidor recebe um aviso por mensagem direta, uma vez por dia. Escolha outro canal no formulário.

Veja também: [Como montar um recrutamento](recrutamento.md), [Mensagens e embeds](mensagens.md), [Tickets](tickets.md), [Gestão de equipe](equipe.md).
