---
description: "Filtros de mensagem do Delfus para Discord: flood, mensagem repetida, marcação em massa, palavras proibidas, links e mais, com punição que aumenta a cada vez e o AutoMod do Discord junto."
---

# Filtros de mensagem

Os filtros de mensagem apagam flood, marcação em massa, palavras proibidas, links e outros abusos no chat do seu servidor Discord, sem ninguém da equipe precisar estar online. Quem repete leva uma punição mais forte a cada vez. E, se você quiser, o AutoMod do próprio Discord trabalha junto: ele barra a mensagem antes de ela aparecer, e o Delfus pune quem insiste.

Fica no [Dashboard](https://admin.delfus.app), em **Proteções > Mensagens**.

## Como funciona

São dez filtros. Cada um olha um tipo de abuso e tem a sua própria chave. A cada mensagem, o Delfus confere os filtros ligados. O primeiro que acusar decide o que acontece:

1. **Apaga a mensagem.** Em flood e mensagem repetida, apaga a rajada inteira, não só a última.
2. **Conta mais uma vez** para aquela pessoa naquele filtro.
3. **Aplica a punição** marcada para aquela vez (se houver).
4. **Avisa a pessoa no canal** com uma linha que some em 8 segundos (se você ligou o aviso).
5. **Registra** no canal de registro: quem foi, em qual canal, qual filtro, quantas vezes e um trecho da mensagem.

O filtro também confere mensagens editadas. Quem manda um texto limpo e depois edita para incluir uma palavra proibida é pego do mesmo jeito, e o registro diz "Pego numa mensagem editada."

!!! example "Exemplo"
    Alguém cola a mesma propaganda seis vezes seguidas no chat geral. O filtro **Mensagem repetida** apaga as cópias, avisa a pessoa no canal e registra no canal da equipe. Na 3ª vez dentro do tempo que você escolheu, ela leva castigo de 10 minutos, sem ninguém da equipe clicar em nada.

### Os dez filtros

| Filtro | O que pega | O que você ajusta |
| --- | --- | --- |
| **Mensagens em sequência** | Muitas mensagens seguidas em poucos segundos (o famoso flood). | Quantas mensagens, em quantos segundos, e se conta **No servidor todo** ou **Em cada canal**. |
| **Mensagem repetida** | A mesma mensagem mandada várias vezes em pouco tempo. | Quantas vezes a mesma mensagem, em quantos segundos. |
| **Marcações em massa** | Uma mensagem que marca muita gente ou muitos cargos de uma vez. | Marcações numa mensagem; se conta marcação de cargo e `@everyone`/`@here`. |
| **Texto deformado** | Letras com marcas empilhadas que sujam a tela (zalgo). Acentos do português não contam. | Nada além das opções comuns. |
| **Anexos** | Programa para Windows (`.exe`, `.bat`, `.scr` e outros), que quase sempre é vírus, ou muitos arquivos em pouco tempo. | **Barrar programas para Windows** e **Limitar a quantidade de anexos**. |
| **Maiúsculas demais** | Mensagem quase toda em CAIXA ALTA. | Porcentagem de maiúsculas e o tamanho mínimo da mensagem para contar. |
| **Palavras proibidas** | Palavras que você não quer no servidor. A lista é sua: o Delfus não traz nenhuma pronta. | **Palavras, uma por linha** (até 500). |
| **Links** | Links para sites que você não liberou, ou que você proibiu. | **Barrar tudo, menos os liberados** ou **Liberar tudo, menos os proibidos**, a lista de sites e **Barrar link disfarçado**. |
| **Emojis demais** | Mensagem com emojis em excesso. | Máximo de emojis numa mensagem. |
| **Textão** | Mensagem com linhas ou caracteres demais, que empurra a conversa para cima. | Máximo de linhas e de caracteres. |

!!! tip "Palavras proibidas: escreva uma vez só"
    A comparação ignora acento, número no lugar de letra (`1d10t4`), letras separadas (`i d i o t a`) e letra esticada (`idiooota`). Ela casa a palavra inteira: "ass" não pega "assassino". Use `*` como curinga: `burr*` pega "burro" e "burrice", e `*otario*` pega a palavra em qualquer lugar.

!!! note "Links e convites"
    Convite de servidor também é link. Se você quer deixar os convites por conta da aba **Convites** ([Anti-invite](anti-invite.md)), libere `discord.gg` na lista de sites do filtro **Links**.

### Punição que aumenta a cada vez

O Delfus conta quantas vezes a pessoa caiu em cada filtro. Em cada filtro você monta até quatro linhas do tipo "a partir da vez X, faça Y". As ações possíveis são **Avisar (advertência)**, **Castigo**, **Expulsar**, **Banir** e **Só alertar a equipe**.

Cada linha vale a partir da vez marcada até a vez da próxima linha. Com advertência na 1ª e castigo na 3ª, a 2ª vez leva advertência de novo e da 3ª em diante é sempre castigo. Sem nenhuma linha, o filtro só apaga a mensagem.

A contagem volta a zero quando a pessoa passa um tempo sem cair no mesmo filtro. Você escolhe esse tempo em **Esquecer as vezes depois de**, de 5 minutos a 24 horas.

Depois de pegar alguém, o Delfus segura as mensagens seguintes da mesma pessoa por 10 segundos: elas são apagadas, mas não contam outra vez nem geram outra punição. Assim, três xingamentos seguidos contam como uma vez só.

### Só observar

Cada filtro tem a opção **Só observar**. Nesse modo o filtro não apaga nem pune ninguém: ele só registra no canal de registro o que teria feito ("Nada foi apagado nem punido. No modo ativo: ..."). Serve para testar no seu servidor antes de ligar de vez, e ver se o filtro pegaria quem não devia.

### Usar o recomendado

Não sabe por onde começar? O botão **Usar o recomendado** liga de uma vez os cinco filtros que a maioria dos servidores usa:

- **Mensagens em sequência** e **Mensagem repetida**, com castigo de 10 minutos a partir da 3ª vez;
- **Marcações em massa**, com castigo de 10 minutos desde a 1ª vez;
- **Texto deformado** e **Anexos** (programa para Windows), que só apagam.

Antes de gravar, o Delfus pergunta como você quer:

- **Aplicar agora:** os filtros passam a apagar e punir na hora.
- **Só observar por uma semana:** nada é apagado nem punido. O Delfus avisa no canal de registro o que teria feito. Depois de uma semana, confira o registro e desligue o **Só observar** dos filtros que acertaram.

Os filtros que você já tinha ligado ficam como estão. O botão fica travado se a tela tiver alteração não salva: salve ou use **Descartar alterações** antes.

### AutoMod do Discord junto com o Delfus

O Discord tem o próprio filtro, o AutoMod. A diferença é o momento: o AutoMod barra a mensagem **antes** de ela aparecer no canal, e continua barrando mesmo se o Delfus estiver fora do ar. O que ele não faz é punir mais forte quem insiste. É aí que o Delfus entra.

No cartão **AutoMod do Discord**, na mesma tela, você tem duas coisas:

**1. Punir quem o AutoMod do Discord barra várias vezes.** O Delfus conta cada mensagem que o AutoMod barrou e aplica a punição a cada vez, do mesmo jeito dos filtros. Só conta regra que barra a mensagem (a que só alerta não conta). Mensagens barradas com menos de 10 segundos de diferença contam uma vez só, e quem fica de fora dos filtros não é punido. Ao ligar, essa parte começa em **Só observar**. Para passar a punir, o Delfus pede confirmação (**Passar a punir?**) e mostra o que vai acontecer.

**2. Regras prontas em um clique.** O Delfus cria as regras no AutoMod do Discord por você:

- **Barrar marcações em massa:** barra a mensagem que marca gente demais e liga a proteção do Discord contra ataques de marcação.
- **Barrar spam:** usa o detector de spam do próprio Discord, que barra mensagens com cara de propaganda e golpe.
- **Barrar minhas palavras proibidas antes de aparecerem:** leva a lista salva do filtro **Palavras proibidas** para o Discord, pelo botão **Levar minha lista para o AutoMod do Discord**. Mudou a lista? Salve e volte para atualizar: o Discord não pega a mudança sozinho.

A lista **Regras do AutoMod do Discord** mostra todas as regras do servidor. As criadas pelo Delfus têm o selo **Criada pelo Delfus** e o botão **Apagar**. As de outra pessoa ou de outro bot aparecem só para consulta: para mudar, use o Discord, em Configurações do servidor > AutoMod.

!!! note "O AutoMod do Discord compara a palavra como foi escrita"
    Disfarces como `1d10t4` ou letras separadas passam pela regra do Discord. Quem pega esses disfarces é o filtro **Palavras proibidas** do Delfus, se ele estiver ligado. Usar os dois juntos cobre os dois casos.

### O que o Delfus não faz

- Não vem com lista de palavras pronta. A lista é sua.
- Não guarda o texto das mensagens. Só um trecho de até 200 caracteres vai para o canal de registro do seu servidor.
- Não posta o registro no canal de sistema nem em canal que você não escolheu.
- Não pune quem está acima do cargo dele, nem quem tem cargo imune (veja [Moderação e punições](moderacao.md)).
- Não edita nem apaga regras do AutoMod criadas por outra pessoa ou outro bot.

## Comandos

Os filtros não têm comando de barra. Eles agem sozinhos sobre as mensagens, e toda a configuração fica no painel.

## Configuração

Abra o [Dashboard](https://admin.delfus.app) e vá em **Proteções > Mensagens**. Ajuste e clique em **Salvar alterações** na barra do rodapé.

<!-- TODO observação padrão -->
Enquanto você não liga e salva um filtro, ele não apaga nem pune ninguém.

**Geral** (vale para todos os filtros):

- **Ligar os filtros de mensagem:** a chave geral. Desligada, nenhum filtro vale, mesmo os ligados abaixo.
- **Canal de registro:** onde o Delfus conta quem caiu em qual filtro, com um trecho da mensagem. Sem canal aqui, o registro vai para o canal de alerta das proteções, se houver. Sem nenhum dos dois, não é postado em lugar nenhum e aparece só em **Punições > Defesas do bot**.
- **Esquecer as vezes depois de:** de 5 minutos a 24 horas (1.440 minutos).
- **Avisar a pessoa no canal:** uma linha marcando a pessoa, que some em 8 segundos. No máximo um aviso a cada 10 segundos por pessoa. Em **Texto do aviso** você troca a frase; em branco, o Delfus usa o texto padrão.

**Quem fica de fora:**

- **Moderadores:** quem pode gerenciar mensagens no servidor.
- **Canais de ticket:** conversas de atendimento abertas pelo Delfus.
- Os cargos e canais que você escolher.

Bots e mensagens de sistema do Discord nunca são filtrados.

**Em cada filtro** (abra o cartão para ver):

- A chave do filtro e os ajustes próprios dele (tabela acima).
- **Só observar.**
- **Apagar a mensagem:** desligue se quiser só punir ou só registrar.
- **Vale para:** **Todo mundo**, **Quem chegou há pouco** (você escolhe quantos dias) ou **Quem não tem cargo**.
- **Canais onde este filtro não vale.** Ex.: maiúsculas liberadas em #memes, links em #divulgação.
- A punição a cada vez.

Cada cartão fechado mostra um resumo do que está valendo, por exemplo: "Apaga; a partir da 3ª vez, castigo de 10 min."

### Defesas do bot

Em **Punições > Defesas do bot** você vê o que os filtros fizeram: o que foi apagado, quem foi punido, o que foi só observado e, em vermelho, quando o Delfus detectou mas **não conseguiu** apagar ou punir. A opção **Só o que falhou** mostra só esses casos. No canal de registro, o mesmo aparece como "Não consegui aplicar..." com o motivo (por exemplo, o cargo da pessoa está acima do cargo do Delfus).

## Exemplos

!!! example "Começar sem medo de errar"
    Clique em **Usar o recomendado** e escolha **Só observar por uma semana**. Escolha um **Canal de registro** só da equipe. Uma semana depois, leia o canal: se os filtros pegaram só quem devia, desligue o **Só observar** de cada um e salve.

!!! example "Palavras proibidas antes de aparecerem"
    Ligue **Palavras proibidas**, escreva a lista e salve. No cartão **AutoMod do Discord**, clique em **Levar minha lista para o AutoMod do Discord**. Agora o Discord barra a palavra antes de ela aparecer, e o filtro do Delfus pega os disfarces que o Discord deixa passar.

!!! example "Links só em um canal"
    Ligue **Links** com **Barrar tudo, menos os liberados** e libere `youtube.com` e `twitch.tv`. Em **Canais onde este filtro não vale**, escolha #divulgação. Fora dali, só passam os sites liberados.

!!! example "Rigor só com quem acabou de chegar"
    No filtro **Links**, em **Vale para**, escolha **Quem chegou há pouco** com 7 dias. Membros antigos postam links à vontade; contas novas, que costumam ser as de golpe, não.

## Requisitos

- **Gerenciar Mensagens** nos canais filtrados, para apagar.
- **Enviar Mensagens** no canal de registro e nos canais onde o aviso aparece.
- A permissão de cada punição que você usar: **Moderar Membros** (castigo), **Expulsar Membros** e **Banir Membros**.
- **Gerenciar Servidor**, para o cartão **AutoMod do Discord**: sem ela, o Discord não avisa o Delfus do que barrou e o Delfus não consegue criar regras. O cartão mostra o selo **Falta permissão** e explica como dar.
- O cargo do Delfus acima do cargo de quem ele vai punir.

## Perguntas frequentes

### Algum filtro vem ligado?
Não. Cada filtro só apaga ou pune depois que você liga e salva. O jeito mais rápido de começar é o **Usar o recomendado**.

### A tela diz "Ainda não está protegendo". O que é isso?
Os filtros precisam que o Discord libere a leitura das mensagens para o Delfus. Enquanto essa liberação estiver em análise, a tela mostra o aviso. Você pode ligar e salvar agora: os filtros passam a valer sozinhos quando o Discord aprovar.

### Os moderadores são filtrados?
Não, se **Moderadores** estiver ligado em **Quem fica de fora** (vem ligado). Moderador aqui é quem pode gerenciar mensagens no servidor.

### Qual a diferença entre um filtro do Delfus e uma regra do AutoMod do Discord?
A regra do Discord barra a mensagem antes de ela aparecer, mesmo com o Delfus fora do ar, mas não pune mais forte quem repete. O filtro do Delfus apaga depois que a mensagem aparece, pega disfarces e pune em degraus. Juntos, um cobre o que o outro não faz.

### Uma pessoa repetiu o abuso e não foi punida. Por quê?
Veja em **Punições > Defesas do bot** com **Só o que falhou**. Os motivos mais comuns: o filtro está em **Só observar**, não há punição marcada para aquela vez, a pessoa tem cargo imune ou o cargo dela está acima do cargo do Delfus.

!!! tip "Dica"
    Comece observando. Uma semana de registro mostra o ritmo real do seu servidor e evita apagar a conversa animada de quem não fez nada de errado.

Veja também: [Anti-invite](anti-invite.md), [Modo raid](modo-raid.md), [Moderação e punições](moderacao.md), [Comandos da equipe](comandos-equipe.md).
