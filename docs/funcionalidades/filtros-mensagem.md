---
description: "Filtros de mensagem do Delfus para Discord: flood, mensagem repetida, marcação em massa, palavras proibidas, links e mais, com punição que aumenta a cada vez."
---

# Filtros de mensagem

Os filtros de mensagem apagam flood, marcação em massa, palavras proibidas, links e outros abusos no chat do seu servidor Discord, sem ninguém da equipe precisar estar online. Quem repete leva uma punição mais forte a cada vez. E, se você quiser, o [AutoMod do Discord](automod-discord.md) trabalha junto: ele barra a mensagem antes de ela aparecer, e o Delfus pune quem insiste.

Fica no [Dashboard](https://admin.delfus.app), em **Proteções > Mensagens**.

## Como funciona

São dez filtros. Cada um olha um tipo de abuso e tem a sua própria chave. A cada mensagem, o Delfus confere os filtros ligados. O primeiro que acusar decide o que acontece:

1. **Apaga a mensagem.** Em flood e mensagem repetida, apaga a rajada inteira, não só a última.
2. **Conta mais uma vez** para aquela pessoa naquele filtro.
3. **Aplica a punição** marcada para aquela vez (se houver).
4. **Avisa a pessoa no chat** com uma linha que some em 8 segundos (se você ligou o aviso).
5. **Registra** no canal de registro: quem foi, em qual canal, qual filtro, quantas vezes e um trecho da mensagem.

O filtro também confere mensagens editadas. Quem manda um texto limpo e depois edita para incluir uma palavra proibida é pego do mesmo jeito, e o registro diz "Pego numa mensagem editada."

!!! example "Exemplo"
    Alguém cola a mesma propaganda seis vezes seguidas no chat geral. O filtro **Mensagem repetida** apaga as cópias, avisa a pessoa no chat e registra no canal da equipe. Na 3ª vez dentro do tempo que você escolheu, ela leva castigo de 10 minutos, sem ninguém da equipe clicar em nada.

### Os dez filtros

| Filtro | O que pega | O que você ajusta |
| --- | --- | --- |
| **Mensagens em sequência** | Muitas mensagens seguidas em poucos segundos (o famoso flood). | Quantas mensagens, em quantos segundos, e se conta **Somando todos os canais** ou **No mesmo canal**. |
| **Mensagem repetida** | A mesma mensagem mandada várias vezes em pouco tempo. | Quantas vezes a mesma mensagem, em quantos segundos. |
| **Marcações em massa** | Uma mensagem que marca muita gente ou muitos cargos de uma vez. | **Marcações numa mensagem**, **Contar marcação de cargo** e **Contar @everyone e @here**. |
| **Texto deformado** | Letras com marcas empilhadas que sujam a tela (zalgo). Acentos do português não contam. | Não tem ajuste. |
| **Anexos** | Programa para Windows (`.exe`, `.bat`, `.scr` e outros), que quase sempre é vírus, ou muitos arquivos em pouco tempo. | **Sempre pegar programa para Windows** e **Limitar a quantidade de anexos**. |
| **Maiúsculas demais** | Mensagem quase toda em CAIXA ALTA. Risada (KKKKK), menção, link e bloco de código não contam. | **Porcentagem de maiúsculas** e **Mínimo de letras**. |
| **Palavras proibidas** | Palavras que você não quer no servidor. A lista é sua: o Delfus não traz nenhuma pronta. | **Palavras, uma por linha** (até 500). |
| **Links** | Links para sites que você não liberou, ou que você proibiu. | **Quais links passam** (**Só passam os liberados** ou **Tudo passa, menos os proibidos**), a lista de **Sites liberados** ou **Sites proibidos** e **Barrar link disfarçado**. |
| **Emojis demais** | Mensagem com emojis em excesso. | **Máximo de emojis numa mensagem**. |
| **Textão** | Mensagem com linhas ou caracteres demais, que empurra a conversa para cima. | **Máximo de linhas** e **Máximo de caracteres**. |

!!! tip "Palavras proibidas: escreva uma vez só"
    A comparação ignora acento, número no lugar de letra (`1d10t4`), letras separadas (`i d i o t a`) e letra esticada (`idiooota`). Ela casa a palavra inteira: "ass" não pega "assassino". Use `*` como curinga: `burr*` pega "burro" e "burrice", e `*otario*` pega a palavra em qualquer lugar.

!!! note "Links e convites"
    Convite de servidor também é link. Se você quer deixar os convites por conta da tela **Convites** ([Anti-invite](anti-invite.md)), libere `discord.gg` na lista de sites liberados do filtro **Links**.

### Punição que aumenta a cada vez

O Delfus conta quantas vezes a pessoa caiu em cada filtro. Em **Punição a cada vez**, dentro de cada filtro, você monta até quatro linhas do tipo "a partir da vez X, faça Y". As ações possíveis são **Avisar (advertência)**, **Castigo**, **Expulsar**, **Banir** e **Só alertar a equipe**. A tela só oferece a punição que você mesmo tem permissão de aplicar no Discord.

Cada linha vale a partir da vez marcada até a vez da próxima linha. Com advertência na 1ª e castigo na 3ª, a 2ª vez leva advertência de novo e da 3ª em diante é sempre castigo. Sem nenhuma linha, o filtro só apaga a mensagem.

A contagem volta a zero quando a pessoa passa um tempo sem cair no mesmo filtro. Você escolhe esse tempo em **Contagem das vezes > Esquecer as vezes depois de**, de 5 minutos a 24 horas.

Depois de pegar alguém, o Delfus segura as mensagens seguintes da mesma pessoa por 10 segundos: elas são apagadas, mas não contam outra vez nem geram outra punição. Assim, três xingamentos seguidos contam como uma vez só.

### Os modos

No topo da tela, **Modo de Mensagens** vale para todos os filtros ligados:

- **Desligada:** nenhum filtro roda, nem o registro do [AutoMod do Discord](automod-discord.md). Os ajustes e o modo de cada filtro ficam guardados.
- **Observando:** os filtros ligados só contam o que fariam. Com canal de registro, avisam a equipe lá ("Nada foi apagado nem punido. No modo ativo: ..."). Nada é apagado nem punido. Serve para testar no seu servidor antes de ligar de vez e ver se o filtro pegaria quem não devia.
- **Agindo:** apaga a mensagem e aplica as punições de cada filtro.

Cada filtro também tem o próprio **Modo deste filtro** (**Observando** ou **Agindo**), dentro do **Ajustar**. Assim você deixa um filtro agindo enquanto os outros observam. Quando os filtros estão em modos diferentes, escolher um modo lá em cima vale para todos. Sem nenhum filtro ligado, escolher **Observando** ou **Agindo** liga os cinco recomendados.

### Observando por padrão

Os filtros já vêm ligados, em observação silenciosa. Num servidor que nunca salvou esta tela, o Delfus confere as mensagens com a configuração padrão e só **conta** o que teria feito: não apaga, não pune e não avisa ninguém, nem no chat nem por mensagem direta. O [AutoMod do Discord](automod-discord.md) entra junto: o Delfus conta quem o AutoMod barrou, sem punir.

Entram nove filtros. **Palavras proibidas** fica de fora, porque depende da sua lista. O filtro **Links** só olha o link disfarçado: sem a sua lista de sites, ele acusaria qualquer link. Mensagem editada não é conferida nesse modo. Moderadores e canais de ticket ficam de fora, como de costume.

Na tela, o cartão **Observando por padrão** (com o selo **Sem avisar ninguém**) mostra **O que ele teria feito nos últimos 7 dias**: quantas vezes cada filtro teria agido. O Delfus guarda até 100 registros por dia em cada proteção, então, num dia muito movimentado, o número real pode ser maior. No começo aparece "Nada contado ainda": os números chegam conforme o servidor é usado. Cada filtro fechado também diz "Observando por padrão: só anota, sem avisar nem apagar."

Em **Quando quiser mudar**, o cartão tem três caminhos:

- **Receber os avisos:** escolha um canal, de preferência privado da equipe, e clique em **Salvar e receber os avisos**. Os filtros continuam sem apagar nem punir, mas a equipe recebe no canal um aviso a cada vez que o Delfus teria agido. Esse canal vira o **Canal de registro**, e o AutoMod do Discord passa a registrar lá também.
- **Passar a agir:** os filtros passam a apagar as mensagens e a punir quem repete. Antes de gravar, o Delfus mostra a lista do que cada filtro vai fazer (**Passar a agir?**). O AutoMod do Discord continua observando por padrão até você mexer na aba dele.
- **Desligar a observação:** o Delfus para de contar, e a tela deixa de mostrar o que ele teria feito. Dá para ligar de novo quando quiser.

Se você mudar qualquer ajuste da tela e salvar, os filtros saem do padrão e passam a seguir o que você salvou. Para desfazer, use **Voltar ao padrão**, no fim da tela: ele apaga os seus ajustes (dos filtros e da ponte com o AutoMod do Discord) e o Delfus volta a só contar, sem avisar ninguém. Para usar os ajustes de novo, é preciso montá-los outra vez.

Em **Punições > Defesas do bot**, o que foi só contado aparece como **Contado por padrão, sem avisar**, separado do que você mandou observar e do que foi feito de verdade. O Delfus não guarda o texto das mensagens nessas contagens, e elas somem depois de 30 dias.

### Usar o recomendado

Não sabe por onde começar? O botão **Usar o recomendado**, ao lado do título **Filtros**, liga de uma vez os cinco filtros que a maioria dos servidores usa:

- **Mensagens em sequência** e **Mensagem repetida**, com castigo de 10 minutos a partir da 3ª vez;
- **Marcações em massa**, com castigo de 10 minutos desde a 1ª vez;
- **Texto deformado** e **Anexos** (programa para Windows), que só apagam.

Antes de gravar, o Delfus pergunta como você quer:

- **Aplicar agora:** os filtros passam a apagar e punir na hora.
- **Só observar por uma semana:** nada é apagado nem punido. O Delfus avisa no canal de registro o que teria feito. Depois de uma semana, confira o registro e passe para **Agindo** os filtros que acertaram.

Os filtros que você já tinha ligado ficam como estão. Enquanto os filtros observam por padrão, o botão não aparece: os caminhos ficam no cartão **Observando por padrão**. O botão fica travado se a tela tiver alteração não salva: salve ou use **Descartar alterações** antes.

### O AutoMod do Discord

O Discord tem o próprio filtro, o AutoMod, que barra a mensagem **antes** de ela aparecer no canal e continua barrando mesmo com o Delfus fora do ar. Ele tem aba própria, **Proteções > AutoMod do Discord**: lá o Delfus cria as regras no Discord por você (inclusive com a sua lista de **Palavras proibidas**) e pune quem o AutoMod barra várias vezes. Veja [AutoMod do Discord](automod-discord.md).

O canal de registro, os cargos e canais de **Quem fica de fora** e o tempo de **Esquecer as vezes depois de** desta tela valem também para o AutoMod do Discord.

### O que o Delfus não faz

- Não vem com lista de palavras pronta. A lista é sua.
- Não guarda o texto das mensagens. Só um trecho de até 200 caracteres vai para o canal de registro do seu servidor.
- Não posta o registro no canal de sistema nem em canal que você não escolheu.
- Não pune quem está acima do cargo dele, nem quem tem cargo imune (veja [Moderação e punições](moderacao.md)).

## Comandos

Os filtros não têm comando de barra. Eles agem sozinhos sobre as mensagens, e toda a configuração fica no painel.

## Configuração

Abra o [Dashboard](https://admin.delfus.app) e vá em **Proteções > Mensagens**. Ajuste e clique em **Salvar alterações** na barra do rodapé.

Se você nunca salvou esta tela, os filtros já estão observando por padrão: contam o que fariam, sem apagar, punir nem avisar ninguém (veja [Observando por padrão](#observando-por-padrao)). Nada é apagado nem punido até você escolher **Passar a agir** ou salvar algum filtro em **Agindo**.

A tela tem estas partes:

- **Modo de Mensagens:** **Desligada**, **Observando** ou **Agindo**, para todos os filtros.
- **Filtros:** os dez filtros, com a contagem de quantos estão ligados e o botão **Usar o recomendado**.
- **Quem fica de fora de todos os filtros:** **Moderadores** (quem pode gerenciar mensagens no servidor), **Canais de ticket** (conversas de atendimento abertas pelo Delfus) e os **Cargos** e **Canais** que você escolher. Bots e mensagens de sistema do Discord nunca são filtrados.
- **Avisos e registro:**
    - **Canal de registro:** onde o Delfus conta quem caiu em qual filtro, com um trecho da mensagem. Sem canal aqui, o registro vai para o canal de alerta de [Golpes em imagem](anti-raid.md), se houver. Sem nenhum dos dois, não é postado em lugar nenhum e aparece só em **Punições > Defesas do bot**. Sem canal escolhido, o botão **Criar #delfus-logs** cria um.
    - **Avisar a pessoa no chat:** uma linha marcando a pessoa, que some em 8 segundos. No máximo um aviso a cada 10 segundos por pessoa. Em **Texto do aviso** você troca a frase; em branco, o Delfus usa o texto padrão.
- **Contagem das vezes:** **Esquecer as vezes depois de**, de 5 minutos a 24 horas (1.440 minutos).

**Em cada filtro**, a chave liga e desliga, e o botão **Ajustar** abre:

- **Quando pega:** os ajustes próprios do filtro (tabela acima).
- **Modo deste filtro:** **Observando** ou **Agindo**.
- **Quem conta:** **Todo mundo**, **Quem chegou há pouco** (você escolhe quantos dias) ou **Quem não tem cargo**.
- **Apagar a mensagem:** desligue se quiser só punir ou só registrar.
- **Punição a cada vez.**
- **Canais fora deste filtro.** Ex.: maiúsculas liberadas em #memes, links em #divulgação.

Cada filtro fechado mostra um resumo do que está valendo, por exemplo: "5 mensagens em 5 s. Apaga; a partir da 3ª vez, castigo de 10 min."

### Defesas do bot

Em **Punições > Defesas do bot** você vê o que os filtros fizeram: o que foi apagado, quem foi punido, o que foi só observado e, em vermelho, quando o Delfus detectou mas **não conseguiu** apagar ou punir. A opção **Só o que falhou** mostra só esses casos. No canal de registro, o mesmo aparece como "Não consegui aplicar..." com o motivo (por exemplo, o cargo da pessoa está acima do cargo do Delfus).

## Exemplos

!!! example "Começar sem medo de errar"
    Não precisa fazer nada: os filtros já começam observando. Para ver cada caso, clique em **Receber os avisos** e escolha um canal só da equipe. Uma semana depois, confira **O que ele teria feito nos últimos 7 dias** e o canal: se os filtros pegaram só quem devia, passe para **Agindo**.

!!! example "Palavras proibidas antes de aparecerem"
    Ligue **Palavras proibidas**, escreva a lista e salve. Na aba **AutoMod do Discord**, ligue a regra **Palavras proibidas**. Agora o Discord barra a palavra antes de ela aparecer, e o filtro do Delfus pega os disfarces que o Discord deixa passar.

!!! example "Links só em um canal"
    Ligue **Links** com **Só passam os liberados** e libere `youtube.com` e `twitch.tv`. Em **Canais fora deste filtro**, escolha #divulgação. Fora dali, só passam os sites liberados.

!!! example "Rigor só com quem acabou de chegar"
    No filtro **Links**, em **Quem conta**, escolha **Quem chegou há pouco** com 7 dias. Membros antigos postam links à vontade; contas novas, que costumam ser as de golpe, não.

## Requisitos

- **Gerenciar Mensagens** nos canais filtrados, para apagar.
- **Enviar Mensagens** no canal de registro e nos canais onde o aviso aparece.
- A permissão de cada punição que você usar: **Moderar Membros** (castigo), **Expulsar Membros** e **Banir Membros**.
- O cargo do Delfus acima do cargo de quem ele vai punir.

## Perguntas frequentes

### Algum filtro vem ligado?
Nove filtros vêm ligados, só observando: eles contam o que fariam, sem apagar, punir nem avisar ninguém. Nenhum apaga ou pune até você escolher **Passar a agir** ou salvar algum filtro em **Agindo**. Veja [Observando por padrão](#observando-por-padrao).

### A tela diz "Precisa de atenção". O que é isso?
Os filtros de texto precisam que o Discord libere a leitura das mensagens para o Delfus. Enquanto essa liberação estiver em análise, a tela mostra o aviso. Você pode ligar e salvar agora: os filtros passam a valer sozinhos quando o Discord aprovar. Enquanto isso, o [AutoMod do Discord](automod-discord.md) já barra palavras e spam, porque não depende dessa leitura.

### Os moderadores são filtrados?
Não, se **Moderadores** estiver ligado em **Quem fica de fora de todos os filtros** (vem ligado). Moderador aqui é quem pode gerenciar mensagens no servidor.

### Qual a diferença entre um filtro do Delfus e uma regra do AutoMod do Discord?
A regra do Discord barra a mensagem antes de ela aparecer, mesmo com o Delfus fora do ar, mas sozinha não pune mais forte quem repete. O filtro do Delfus apaga depois que a mensagem aparece, pega disfarces e pune em degraus. Juntos, um cobre o que o outro não faz.

### Uma pessoa repetiu o abuso e não foi punida. Por quê?
Veja em **Punições > Defesas do bot** com **Só o que falhou**. Os motivos mais comuns: o filtro está em **Observando**, não há punição marcada para aquela vez, a pessoa tem cargo imune ou o cargo dela está acima do cargo do Delfus.

!!! tip "Dica"
    Comece observando. Uma semana de registro mostra o ritmo real do seu servidor e evita apagar a conversa animada de quem não fez nada de errado.

Veja também: [AutoMod do Discord](automod-discord.md), [Anti-invite](anti-invite.md), [Modo raid](modo-raid.md), [Moderação e punições](moderacao.md), [Comandos da equipe](comandos-equipe.md).
