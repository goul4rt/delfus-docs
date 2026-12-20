---
description: "Alertas sociais do Delfus no Discord: aviso automático de vídeo novo no YouTube, post no Bluesky (com a foto do post), Reddit, podcast e qualquer feed RSS, com mensagem personalizada."
---

# Alertas sociais

O Delfus avisa num canal do seu servidor Discord quando uma fonte que você segue publica algo novo: vídeo no YouTube, post no Bluesky, post num subreddit, episódio de podcast ou item de qualquer feed RSS. O aviso sai com título, link e imagem, no formato padrão ou numa mensagem montada por você.

## Como funciona

Você cria um alerta por fonte: escolhe a plataforma, diz quem seguir e o canal onde o aviso cai. A cada 10 minutos, mais ou menos, o Delfus confere se a fonte publicou algo novo e posta o aviso.

As fontes disponíveis:

| Fonte | O que você informa | Quando avisa |
| --- | --- | --- |
| **YouTube** | `youtube.com/@canal`, `@handle` ou o link de um vídeo do canal | Vídeo novo no canal |
| **Bluesky** | O handle (ex.: `fulano.bsky.social`) | Post novo da pessoa |
| **Reddit** | O nome do subreddit (ex.: `discordapp`) | Post novo no subreddit |
| **Podcast** | A URL do feed do podcast | Episódio novo |
| **RSS** | A URL de qualquer feed RSS ou Atom | Item novo no feed |

X (Twitter), Instagram e Kick aparecem como "ainda não disponíveis". Dá para clicar e pedir para ser avisado quando chegarem.

Quando você cria o alerta, o Delfus anota o que a fonte já tinha publicado e não posta nada disso. Só o que sair depois vira aviso.

### A imagem do aviso

O aviso mostra a imagem do que foi publicado:

- **YouTube:** a capa do vídeo.
- **Bluesky:** a foto do post. Se o post tem vídeo, a capa do vídeo. Se tem várias fotos, a primeira. Se tem um link com cartão, a imagem do cartão. Se cita outro post e traz uma foto própria, a foto do próprio post, nunca a do post citado.

O post do Bluesky sai **sem imagem** quando:

- é só texto, ou só cita outro post;
- foi apagado antes de o Delfus buscar a imagem;
- o post ou a conta está marcado como conteúdo sensível (adulto, nudez, violência) ou a conta só mostra posts para quem tem login.

Nesses casos o aviso sai normalmente, só sem a imagem. Se o Bluesky demorar a responder, o aviso também sai sem imagem, para não atrasar os outros.

### Mensagem padrão ou personalizada

Com **Mensagem personalizada** desligada, o Delfus posta o aviso padrão: canal, título, link e a imagem do vídeo ou do post. Nesse modo, o campo **Imagem de capa (opcional)** troca a imagem do vídeo ou do post por uma imagem fixa sua, como um banner.

Ligando **Mensagem personalizada**, você monta o aviso do seu jeito, com texto, embeds e botões, e usa variáveis que o Delfus troca pelos dados de cada publicação:

| Variável | Vira |
| --- | --- |
| `{{videoTitle}}` | Título do vídeo ou post |
| `{{videoUrl}}` | Link do vídeo ou post |
| `{{videoDescription}}` | Descrição do vídeo ou post |
| `{{videoThumbnail}}` | Imagem do post: capa do vídeo no YouTube; no Bluesky, a foto, a capa do vídeo ou a imagem do link |
| `{{channelName}}` | Nome do canal ou da fonte |
| `{{channelUrl}}` | Link do canal ou da fonte |

Use `{{videoThumbnail}}` como imagem do embed. O modelo inicial da mensagem personalizada já vem assim. Quando a publicação não tem imagem, o Delfus tira o espaço da imagem e posta o resto da mensagem.

Para mencionar um cargo no aviso, use o botão de cargo no texto da mensagem.

## Comandos

Os alertas sociais são configurados só pelo painel. Não há comando no Discord.

## Configuração

No [Dashboard](https://admin.delfus.app), vá em **Engajamento › Alertas sociais**.

1. Clique em **Novo alerta** (no primeiro alerta, a escolha da fonte já aparece na tela).
2. Escolha a fonte: **YouTube**, **Reddit**, **Bluesky**, **Podcast** ou **RSS**.
3. Preencha o campo da fonte, como **Handle do Bluesky** ou **Canal do YouTube**.
4. Em **Canal de destino**, escolha onde o aviso cai.
5. Se quiser ver como fica, use **Enviar alerta de teste**. A amostra aparece no canal e some em 2 minutos.
6. Decida entre o aviso padrão (com **Imagem de capa** opcional) e a **Mensagem personalizada**.
7. Deixe **Alerta ativado** ligado e clique em **Salvar alerta**.

A lista mostra cada alerta com **Fonte**, **Feed**, **Canal**, **Banner** e **Ativado**. Dá para ligar e desligar pela chave da linha, editar ou excluir.

## Exemplos

!!! example "Post do Bluesky com foto"
    Crie um alerta **Bluesky** com o handle da sua comunidade e o canal `#novidades`, com o aviso padrão. Quando sair um post com foto, o aviso chega com o texto, o link e a foto. Um post só de texto chega sem imagem.

!!! example "Aviso personalizado com a imagem do post"
    Ligue **Mensagem personalizada**, escreva no texto `📢 {{channelName}} postou!` e, no embed, ponha `{{videoTitle}}` no título, `{{videoUrl}}` no link e `{{videoThumbnail}}` na imagem. Cada post do Bluesky ou vídeo do YouTube aparece com a imagem dele.

!!! example "Banner fixo em vez da capa"
    Para todo aviso sair com a mesma arte, deixe a mensagem personalizada desligada e cole a URL do banner em **Imagem de capa**. Ela substitui a imagem do vídeo ou do post.

## Requisitos

No canal de destino, o Delfus precisa de **Ver canal**, **Enviar mensagens** e **Inserir links** (para o aviso sair com imagem e embed). A fonte precisa ser pública: perfil do Bluesky que só mostra posts com login não funciona.

## Perguntas frequentes

### Postei agora e o aviso não saiu. Por quê?
O Delfus confere as fontes a cada 10 minutos, mais ou menos. Espere um pouco. Confira também se o alerta está ativado e se o Delfus pode escrever no canal.

### Criei o alerta e ele não postou os vídeos antigos. É normal?
É. Ao criar o alerta, o Delfus só marca o que já existia. Os avisos começam a partir da próxima publicação.

### O post do Bluesky tinha foto, mas o aviso saiu sem. O que houve?
Pode ser conteúdo marcado como sensível, post apagado logo depois de publicado ou o Bluesky demorando a responder naquela hora. O aviso sai mesmo assim, só sem a imagem.

### A imagem funciona no Reddit e no podcast?
A variável `{{videoThumbnail}}` traz imagem no YouTube e no Bluesky. Nas outras fontes ela fica vazia, e o Delfus posta o aviso sem imagem. Se quiser uma imagem fixa, use **Imagem de capa** no aviso padrão.

### O Delfus posta publicações antigas que apareceram atrasadas no feed?
Não. O que tem mais de 48 horas na hora de postar é ignorado. Isso evita uma enxurrada de avisos velhos, por exemplo depois de o bot ficar fora do ar.

!!! tip "Dica"
    Antes de salvar, use **Enviar alerta de teste**. Você vê o formato do aviso no canal real sem esperar a próxima publicação.

Veja também: [Mensagens e embeds](mensagens.md), [Automações de canal](automacoes.md).
