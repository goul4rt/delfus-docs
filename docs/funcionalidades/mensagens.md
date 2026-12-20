---
description: "Editor de mensagens e embeds do Delfus: monte, salve e publique mensagens no Discord via bot ou webhook, com variáveis e edição após o envio."
---

# Mensagens e Embeds

Monte mensagens e embeds completos num editor visual, salve como modelos reutilizáveis e publique no canal do Discord que quiser. O Delfus envia como ele mesmo ou através de um webhook com nome e avatar personalizados. Depois de publicar, dá para editar a mensagem já enviada sem apagar e repostar.

No painel, fica em **Engajamento > Mensagens & cargos** (`/dashboard/messages`).

![Editor de mensagens e embeds no painel do Delfus](../assets/dashboard/mensagens.webp){ .dx-shot width="1200" height="934" fetchpriority=high }

*Editor de mensagens e embeds no [Dashboard](https://admin.delfus.app) (dados de demonstração).*

## Como funciona

O fluxo tem três etapas: você edita, salva e envia.

**Editar.** O editor é dividido em duas colunas: o formulário à esquerda e uma prévia ao vivo à direita (no desktop; no mobile a prévia abre num painel lateral). Cada alteração no formulário aparece na prévia na hora. O editor tem desfazer/refazer e um contador de caracteres dos embeds. O formulário se divide em seções: Remetente, Conteúdo, Embeds, Botões de link e Botões com ação.

**Salvar.** Toda mensagem é salva com um nome (ex.: "Boas-vindas", "Regras", "Anúncio"). O modelo salvo guarda todo o conteúdo e fica disponível para reenviar ou editar depois. Você precisa salvar antes de poder enviar.

**Enviar.** Ao enviar, você escolhe o canal de destino e o modo (Bot ou Webhook). O painel chama o bot, que entrega a mensagem no canal e devolve o link do Discord. Cada envio vira um registro na lista "Envios" da mensagem, com canal, modo e data. A partir desse registro você consegue reenviar para atualizar a mensagem publicada.

O envio é imediato: você clica em Enviar e a mensagem aparece no canal. Para o bot postar sozinho em horários marcados, use as [mensagens agendadas](automacoes.md#mensagens-agendadas).

### Modos de envio

| Modo | Quem aparece como autor | Quando usar |
| --- | --- | --- |
| **Bot** | O próprio bot Delfus (nome e avatar do bot) | Anúncios oficiais, mensagens do servidor |
| **Webhook** | Nome e avatar que você definir na seção Remetente | Personalizar a identidade do remetente |

No modo Webhook você pode definir um **Nome** (até 80 caracteres) e uma **URL de avatar**. O nome não pode conter "clyde" nem "discord", nem ser "everyone" ou "here" (restrições do Discord). No modo Bot esses campos ficam indisponíveis.

### Como o bot entrega

Quando você confirma o envio, o painel manda os dados para o bot. O bot localiza o servidor no shard correto, resolve as variáveis, confere se tem as permissões necessárias e então envia.

No modo **Bot**, ele posta direto no canal. No modo **Webhook**, ele procura um webhook chamado "Delfus" no canal e cria um caso não exista. Para editar uma mensagem enviada por webhook, o bot reusa o mesmo webhook.

Canais de texto, de anúncio e threads recebem mensagens. Em threads, o webhook fica no canal-pai e a mensagem é postada dentro da thread.

Se faltar permissão, o bot recusa o envio e informa o que está faltando. Permissões exigidas: Ver Canal, Enviar Mensagens (ou Enviar Mensagens em Threads), Inserir Links. No modo Webhook, também Gerenciar Webhooks.

## Configuração

### Conteúdo

Texto simples da mensagem, acima dos embeds. Até 2000 caracteres. Aceita a formatação Markdown do Discord. A mensagem precisa ter pelo menos uma destas coisas: texto, um embed ou um botão.

### Embeds

Até 10 embeds por mensagem. Cada embed pode ter:

- **Título** (até 256) e **URL** do título
- **Descrição** (até 4096)
- **Cor** da barra lateral
- **Autor**: nome (até 256), URL e ícone
- **Rodapé**: texto (até 2048) e ícone, mais um **timestamp**
- **Imagem** e **thumbnail** (por URL)
- **Campos** (até 25): cada um com nome (até 256), valor (até 1024) e a opção de exibir lado a lado (inline)

A soma de todos os textos dos embeds (títulos, descrições, rodapés, nomes de autor, nomes e valores de campos) não pode passar de 6000 caracteres no total. O contador no topo do editor mostra esse valor e fica vermelho quando estoura.

### Botões de link

Botões que levam a uma URL externa, organizados em até 5 linhas com até 5 botões cada. Cada botão tem um texto (até 80 caracteres), uma URL de destino (precisa começar com `https://`) e, se quiser, um emoji. Botão de link só abre o endereço: não faz nada no bot.

### Botões com ação

Na seção **Botões com ação**, os botões e menus fazem algo quando alguém clica. Em **+ Adicionar**, escolha (até 25 por mensagem):

- **Botão:** um botão com uma ação.
- **Menu:** uma lista de opções, cada uma com a sua ação.

Cada botão ou opção de menu tem um **Tipo de ação**:

| Tipo de ação | O que acontece ao clicar |
| --- | --- |
| **Responder com texto** | O bot responde com o texto que você escreveu. |
| **Responder com um embed** | O bot responde com um embed que você criou em Mensagens. O mesmo embed serve para vários botões. |
| **Dar/remover cargo** | O bot dá ou tira um cargo de quem clicou. |
| **Abrir ticket** | Abre um ticket na categoria que você escolher (veja [Tickets](tickets.md)). |
| **Abrir formulário** | Abre uma janela com as perguntas de um formulário. As respostas vão para o canal da equipe (veja [Formulários](formularios.md)). |

Uma mensagem com botões com ação vira um **painel de botões** e fica fixa num canal. Para colocá-la no Discord, você publica o painel num canal. Se ele só deve aparecer quando alguém clicar em outro painel, use **Salvar sem publicar** na janela de publicar e escolha este painel em **Responder com um embed** no botão ou menu de lá.

#### Onde a resposta aparece

Nas ações de responder (texto ou embed), você escolhe onde a resposta aparece:

- **Responder só para quem clicou:** a resposta aparece no canal, mas só quem clicou vê.
- **Enviar por DM:** a resposta vai para a mensagem direta (DM) de quem clicou, com o nome do servidor no topo. No canal, só quem clicou vê o aviso "Te mandei por DM.".

Com **Enviar por DM** ligado, a opção "Responder só para quem clicou" some, porque a resposta já é só da pessoa. A resposta fica no servidor, só para quem clicou, nestes casos:

- a pessoa está com as mensagens diretas fechadas;
- a pessoa pediu várias DMs seguidas (depois de um minuto, o bot volta a mandar por DM);
- a resposta tem botões ou menus com ação, que não funcionam na DM;
- a resposta é grande demais para caber na DM junto com o nome do servidor.

Em todos esses casos, o bot diz à pessoa por que a resposta ficou ali.

#### Dar, tirar e trocar cargo

Na ação **Dar/remover cargo**, escolha o **Cargo** e, em **O que faz**:

- **Alternar:** o primeiro clique dá o cargo e o segundo tira.
- **Dar:** só dá o cargo; clicar de novo não tira.
- **Tirar:** só tira o cargo de quem tem; clicar de novo não dá.

Opções extras para **Alternar** e **Dar**:

- **Só um por vez:** troca entre os outros botões de cargo do mesmo painel que também estão marcados assim. Ao receber este cargo, a pessoa perde o dos outros. Bom para escolher uma cor ou um pronome só.
- **Tirar estes cargos ao dar (opcional):** escolha até 5 cargos que saem quando o botão dá o cargo, mesmo que não estejam em nenhum botão do painel. É a troca de cargo.

Em qualquer modo, **Mensagem ao dar** e **Mensagem ao tirar** (opcionais) definem o texto que quem clicou vê. Use `{cargo}` para o nome do cargo. Só quem clicou vê essa resposta.

!!! example "Verificação com troca de cargo"
    Crie um botão "Verificar" com a ação **Dar/remover cargo**, cargo "Membro", **O que faz: Dar**. Em **Tirar estes cargos ao dar**, escolha "Não verificado". Quem clica ganha "Membro" e perde "Não verificado" no mesmo clique.

Na troca de cargo, o bot dá o cargo primeiro e depois tira os outros. Se algum cargo não puder sair, o que deu certo fica, e a pessoa vê qual cargo não saiu e por quê. No modo **Dar**, quem já tem o cargo também perde os cargos da lista ao clicar. No modo **Alternar**, se o clique tirar o cargo, os cargos da lista não voltam: o bot não devolve cargos.

!!! note "Permissões para cargos"
    Para dar e tirar cargos, o bot precisa da permissão **Gerenciar cargos**, e o cargo do bot precisa estar **acima** de todos os cargos que ele dá ou tira. Cargos controlados por uma integração (de outro bot, por exemplo) não podem ser dados nem tirados por botão. Em **Tirar estes cargos ao dar**, o painel só oferece cargos abaixo do seu e avisa quando um cargo escolhido está acima do bot.

#### Restringir quem pode usar

Ligue **Restringir quem pode usar** num botão para escolher os **Cargos que podem usar**. Quem não tem um desses cargos vê o **Aviso para quem não pode**.

#### Publicar o painel

Ao publicar um painel de botões, aparece um aviso com o canal onde ele saiu (por exemplo, "Painel publicado em #regras.") e o atalho **Ver no Discord**, que abre a mensagem publicada. Se o painel estiver desativado, ele é salvo mas não sai no canal, e o aviso diz isso. Se o Discord recusar a publicação, o aviso diz que o painel foi salvo, mas não publicado.

### Variáveis

Use variáveis no texto e nos embeds. O bot as substitui pelos valores reais no momento do envio. Na prévia do editor elas aparecem com valores de exemplo.

| Variável | Substituída por | Exemplo |
| --- | --- | --- |
| `{{server}}` | Nome do servidor | Delfus Community |
| `{{memberCount}}` | Quantidade de membros | 1234 |
| `{{serverIcon}}` | URL do ícone do servidor | (link do ícone) |

O botão **Variáveis** na barra do editor lista todas e copia o token com um clique. As variáveis funcionam em qualquer campo de texto: conteúdo, título, descrição, campos, rodapé.

### Importar/Exportar JSON

O editor tem um diálogo de JSON para colar ou copiar a estrutura completa da mensagem. Útil para reaproveitar uma mensagem montada em outra ferramenta ou versionar o conteúdo fora do painel.

### Limites de uma olhada

| Item | Limite |
| --- | --- |
| Texto da mensagem | 2000 |
| Embeds por mensagem | 10 |
| Título do embed | 256 |
| Descrição do embed | 4096 |
| Campos por embed | 25 |
| Nome do campo | 256 |
| Valor do campo | 1024 |
| Rodapé | 2048 |
| Total de texto (todos os embeds) | 6000 |
| Linhas de botões | 5 |
| Botões por linha | 5 |
| Rótulo do botão | 80 |
| Nome do webhook | 80 |

## Exemplos

!!! example "Anúncio simples como o bot"
    1. Em `/dashboard/messages`, crie uma nova mensagem e dê um nome ("Anúncio").
    2. Na seção Conteúdo, escreva o texto. Use `{{server}}` para inserir o nome do servidor.
    3. Salve.
    4. Clique em Enviar, escolha o canal, deixe o modo em **Bot** e confirme.
    5. Use "Ver no Discord" no aviso de sucesso para conferir.

!!! example "Mensagem de regras com embed e webhook personalizado"
    1. Crie a mensagem e abra a seção Remetente. Troque para **Webhook** e defina Nome ("Regras do Servidor") e a URL de um avatar.
    2. Em Embeds, adicione um embed com título, descrição e uma cor. Inclua campos para cada regra.
    3. Em Botões, adicione um botão de link ("Servidor" → URL do convite).
    4. Salve e envie no modo Webhook.

!!! example "Atualizar uma mensagem já publicada"
    1. Abra a mensagem salva. Edite o que precisar (texto, embed, botões).
    2. Salve.
    3. No card **Envios**, clique em **Atualizar publicação** no envio que quer atualizar.
    4. O bot reedita a mensagem original no mesmo canal e modo, sem repostar.

## Perguntas frequentes

### Consigo agendar o envio?
Não por esta tela: aqui o envio é imediato. Para postar sozinho em horários que se repetem, crie uma [mensagem agendada](automacoes.md#mensagens-agendadas) em **Automações**.

### A mensagem publicada some se eu editar o modelo no painel?
Não. Editar o modelo salvo não toca na mensagem já publicada. Para refletir as mudanças no Discord, use **Atualizar publicação** no card Envios.

### Posso enviar a mesma mensagem para vários canais?
Sim. Cada envio cria um registro próprio. Envie de novo escolhendo outro canal e cada publicação fica listada separadamente em Envios.

### Por que o envio falhou por permissão?
O bot precisa de Ver Canal, Enviar Mensagens (ou Enviar Mensagens em Threads) e Inserir Links no canal de destino. No modo Webhook, também Gerenciar Webhooks. A mensagem de erro indica o que falta.

### Posso editar uma mensagem que foi apagada no Discord?
Não. Se a mensagem original foi removida, o bot avisa que ela não existe mais. Envie uma nova.

### Qual a diferença entre Bot e Webhook?
No modo Bot a mensagem aparece como o bot Delfus. No modo Webhook ela aparece com o nome e avatar que você definir. O conteúdo é o mesmo; muda só a identidade do remetente.

### O botão que responde por DM não mandou nada no privado. Por quê?
Quase sempre a pessoa está com as mensagens diretas fechadas. Nesse caso, a resposta aparece no canal, só para ela, com o motivo. O mesmo acontece se ela clicar muitas vezes seguidas ou se a resposta tiver botões com ação.

### O botão deu o cargo, mas não tirou o outro. Por quê?
O cargo que devia sair provavelmente está acima do cargo do bot, ou o bot está sem a permissão Gerenciar cargos. A pessoa vê na resposta qual cargo não saiu. Suba o cargo do bot acima dele e peça para clicar de novo.

### As variáveis funcionam dentro dos embeds e botões?
Sim. O bot resolve as variáveis em qualquer campo de texto da mensagem no momento do envio.

Veja também: [Boas-vindas e despedida](recepcao.md), [Cargos por reação](reaction-roles.md), [Automações de canal](automacoes.md).
