---
description: "Como montar um recrutamento de equipe no Discord com o Delfus: formulário de candidatura pelo modelo pronto, revisão por quem decide, tags no fórum, cargo ou entrevista em ticket ao aprovar."
---

# Como montar um recrutamento

Este roteiro monta um recrutamento completo para uma ou mais equipes do servidor (Moderação, Eventos, Design...). O membro escolhe a equipe, responde à candidatura numa janela do Discord, e quem decide aprova ou recusa ali mesmo. Ao aprovar, a pessoa ganha o cargo da equipe ou vai para uma entrevista em ticket.

Tudo usa [Formulários](formularios.md), [Mensagens e embeds](mensagens.md) e, se houver entrevista, [Tickets](tickets.md).

## Antes de começar

Para cada equipe, prepare no Discord:

- **Um cargo da equipe** (ex.: `Moderação`) e **um cargo de quem decide** (ex.: `Líder da Moderação`). O cargo do Delfus precisa ficar acima do cargo da equipe.
- **Um fórum privado só para as candidaturas daquela equipe**, visível para quem decide. Cada candidatura vira um post. Um canal privado também serve, mas o fórum é mais organizado.
- **Tags no fórum** para acompanhar a decisão, por exemplo `Aguardando`, `Aprovado` e `Recusado`. Crie em **Editar canal › Tags**.
- **Se quiser entrevista:** uma categoria de ticket "Entrevista – Moderação" em **Tickets**, com o cargo de quem decide em **Cargos extras de atendimento**.

## 1. Monte o formulário pelo modelo

1. No [Dashboard](https://admin.delfus.app), vá em **Formulários**, clique em **Novo formulário** e escolha o modelo **Recrutamento**.
2. Em **Nome da equipe**, escreva "Moderação".
3. Em **Como a candidatura é aprovada**, escolha **Direto: dar o cargo da equipe** (e o cargo `Moderação`) ou **Com entrevista: abrir um ticket** (e a categoria "Entrevista – Moderação").
4. Em **Quem decide (opcional)**, escolha `Líder da Moderação`.
5. Em **Para onde vão as candidaturas**, escolha **Fórum** e o fórum da equipe.
6. Clique em **Montar formulário**.

O editor abre com o formulário montado e **desligado**: nada foi salvo ainda. Antes de salvar:

- Revise as cinco perguntas. Todas são editáveis.
- No passo **Respostas**, em **Para onde vão as respostas**, escolha as [tags que mudam com a decisão](formularios.md#tags-que-mudam-com-a-decisao): `Aguardando` enquanto aguarda, `Aprovado` ao aprovar e `Recusado` ao recusar.
- No passo **Ajustes**, preencha **Fecha em** se as inscrições têm data para fechar, e ligue o formulário.
- Clique em **Salvar formulário**. A janela **Publicar formulário** abre em seguida; para este roteiro, feche e siga para o passo 3, que monta a mensagem da equipe.

## 2. Repita para as outras equipes

Rode o modelo de novo para cada equipe, com o nome, o cargo, quem decide e o fórum dela.

Outra opção: na lista, use **Duplicar** no formulário pronto. A cópia nasce desligada. Troque o título, o destino, as tags, quem decide e o cargo de **Quando aprovar**, e ligue.

## 3. Monte a mensagem de cada equipe

Em **Mensagens & cargos**, crie uma mensagem por equipe, com o que ela faz, os requisitos e quanto tempo pede por semana. Em **Botões com ação**, adicione um botão "Quero me candidatar" com a ação **Abrir formulário** e escolha o formulário da equipe. Veja [Ligar a um botão ou menu](formularios.md#ligar-a-um-botao-ou-menu).

Essas mensagens não precisam ficar num canal: ao publicar, use **Salvar sem publicar**, e elas aparecem só quando alguém escolher a equipe no menu do passo 4.

## 4. Monte o menu de entrada

Crie uma mensagem com um **Menu** "Para qual equipe você quer entrar?", com uma opção por equipe. Cada opção usa **Responder com um embed**, só para quem clicou, com a mensagem da equipe do passo 3. Publique no canal de recrutamento.

!!! tip "Atalho"
    A opção do menu pode usar **Abrir formulário** direto, sem a mensagem da equipe. Nesse caso, ponha a descrição da equipe como **Texto de instrução** dentro do formulário. Ele conta como um dos 5 campos, então sobram 4 perguntas.

<!-- sem teste real em 02/12/2026: o botão "Abrir formulário" dentro de uma resposta escondida ("Responder com um embed" apontando para um painel de botões). O código trata esse botão como qualquer outro, mas ninguém clicou de verdade; testar antes de publicar esta página. -->

## 5. Teste antes de divulgar

Com a sua conta (quem tem Gerenciar Servidor), abra o menu, escolha a equipe e envie uma candidatura. Se você ainda não tinha respondido, esse primeiro envio é comum. Os seguintes saem como [teste da equipe](formularios.md#testar-o-seu-formulario) e não contam para "uma vez só". Todos passam pelo fluxo inteiro. Confira:

- o post no fórum, com a tag de aguardando;
- **Aprovar**: a tag troca, a DM chega e o cargo é dado (ou o ticket de entrevista abre);
- **Recusar**, numa segunda candidatura de teste: a tag troca e a DM chega.

Depois, apague os posts do teste e tire o cargo da sua conta, se for o caso. Se puder, peça a alguém sem cargo de equipe para conferir o que um membro vê.

## O que dá e o que não dá para fazer hoje

- **No máximo 5 campos por formulário**, e o **Texto de instrução** conta como um. O que não couber, pergunte na entrevista.
- **Quem foi recusado não se candidata de novo ao mesmo formulário** por cerca de 13 meses, por causa de **Cada pessoa responde uma vez só**. Para abrir uma rodada nova, duplique o formulário e troque o botão para a cópia.
- **A mesma pessoa pode se candidatar a mais de uma equipe.**
- **A confirmação ao enviar aparece só para a pessoa, no servidor**, e não vai por DM. A DM da decisão tem o texto do Delfus mais o motivo que vocês escreverem.
- **"Pedir mais informações" manda a pergunta por DM, mas a pessoa não responde pelo bot.** Diga na pergunta onde ela deve responder. Para uma conversa, use a entrevista em ticket.
- **O ticket de entrevista também aparece para os cargos de equipe gerais dos tickets**, não só para quem decide naquela categoria.
- **As candidaturas ficam no fórum até alguém apagar.** O Delfus não guarda cópia (veja [Privacidade](formularios.md#privacidade-o-que-o-delfus-guarda)). Apague ou arquive os posts depois de decidir.

Veja também: [Formulários](formularios.md), [Tickets](tickets.md), [Mensagens e embeds](mensagens.md).
