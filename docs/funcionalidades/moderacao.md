---
description: "Moderação do Delfus no Discord: warns, mutes, kicks e bans com punições automáticas em escada, expiração de advertências e histórico completo."
---

# Moderação e punições

Warns, mutes, kicks e bans no servidor Discord num fluxo único, com checagens de segurança automáticas e histórico permanente. Você decide a punição; o Delfus avisa o usuário, registra e escala.

![Configuração de moderação no painel do Delfus](../assets/dashboard/moderacao.webp){ .dx-shot width="1200" height="1227" fetchpriority=high }

*Configuração de moderação no [Dashboard](https://admin.delfus.app) (exemplo com dados de demonstração).*

## Como funciona

Toda punição começa com um comando da staff e passa pelas mesmas checagens antes de agir.

Primeiro o bot confere o alvo: ninguém pune a si mesmo, e mute, ban e kick não funcionam em outros bots. Depois valida a hierarquia de cargos. O cargo do bot e o seu precisam estar acima do cargo da pessoa. Isso vale até para Administradores: você não pune alguém com cargo igual ou maior que o seu.

Banir, silenciar e expulsar pedem **Confirmar / Cancelar** antes de agir. Advertir, remover advertência e remover silêncio vão direto (o `/advertir` só pergunta antes quando outro moderador puniu a mesma pessoa há pouco, veja [Aviso de punição recente](#aviso-de-punicao-recente)). Aplicada a punição, a pessoa pode receber um aviso por DM (se você ativou), o canal da staff pode ser notificado e tudo fica gravado no histórico.

!!! example "Exemplo"
    Alguém posta um print de golpe no chat. Você roda `/banir`, confirma no botão e pronto: o Delfus apaga as mensagens das últimas 24h do autor, manda uma DM com o motivo (e o botão **Solicitar apelo**, se o servidor aceita apelos pelos tickets) e registra tudo no histórico. A staff vê no resultado se a DM chegou.

### Punições que se escalam sozinhas

Cada aviso soma um ponto no contador da pessoa. Você define o que acontece ao bater um número exato: silenciar, expulsar, banir, dar ou tirar um cargo.

A staff só usa `/advertir` e o bot escala a punição sozinho. Ele ainda mostra uma barra de progresso a cada advertência, tipo `Avisos: ▓▓░ 2/3 → mute 1h`, então todo mundo enxerga o que vem pela frente.

### Segunda chance pra quem se comporta

Com a **expiração de warns** ativada, advertências antigas deixam de contar depois do prazo que você escolher (ex.: 30 dias sem novas confusões). O contador é recalculado. Se a queda desfizer um gatilho de "adicionar cargo" (tipo um cargo de observação), o Delfus tira o cargo de volta automaticamente. Se quiser, ele publica um reconhecimento de bom comportamento no canal de logs.

!!! note "Detalhe"
    Gatilhos de **remover** cargo não são revertidos. O bot não devolve um cargo retirado, para não reconceder algo privilegiado por engano.

### Histórico e auditoria

O `/historico` mostra o histórico completo de uma pessoa: quem puniu, tipo, motivo, data, duração e se foi auto-ação. Punição corrigida depois aparece com "(editado)". O **registro de ações (action log)** pode publicar num canal de auditoria quase tudo que rola no servidor: mensagens apagadas, entradas e saídas, mudanças de cargo, bans. Sempre identificando o autor pelo log de auditoria do Discord.

### Cargos imunes

Escolha cargos que o Delfus nunca pune. Quem tem um deles não é punido pelos comandos `/advertir`, `/silenciar`, `/expulsar` e `/banir`. Se alguém da equipe tentar, o bot responde que o membro está protegido pelo cargo e não aplica nada.

As defesas automáticas ([golpes em imagem](anti-raid.md), [convites](anti-invite.md), canal-armadilha, [filtros de mensagem](filtros-mensagem.md) e [AutoMod do Discord](automod-discord.md)) também respeitam a lista. Elas ainda apagam a mensagem problemática, mas não punem a pessoa: só registram o caso e avisam a equipe que ela foi detectada e tem cargo imune. O `/recentes` deixa os imunes de fora da lista.

!!! warning "Uma exceção"
    O [Anti-nuke](equipe-invadida.md) não respeita esta lista. Se um moderador imune começar a apagar canais ou banir em massa, ela age do mesmo jeito.

Use para a equipe de confiança, bots parceiros ou cargos de staff que nunca devem levar castigo por engano. Até 20 cargos.

### Motivos prontos

Cadastre até 25 motivos, cada um com um **Rótulo** curto (até 40 caracteres, ex.: "Divulgação") e um **Texto** completo (até 300, ex.: "Divulgação sem autorização (regra 4).").

Quando alguém da equipe escreve o motivo em `/advertir`, `/silenciar`, `/expulsar`, `/banir` ou `/caso motivo`, os motivos prontos aparecem como sugestão. Escolher um grava o texto completo. Escrever um motivo livre continua valendo.

Assim a pessoa punida lê sempre a mesma explicação, e o histórico fica fácil de comparar.

### Aviso de punição recente

Dois moderadores vendo a mesma confusão podem punir a mesma pessoa duas vezes. Para evitar isso, se outro moderador puniu alguém há pouco, o Delfus avisa antes de você aplicar outra punição:

- No `/advertir`, ele mostra quem deu o aviso e quando, e pergunta **Aplicar** ou **Cancelar**.
- No `/silenciar`, `/expulsar` e `/banir`, o aviso aparece dentro da confirmação que esses comandos já pedem.

Você escolhe por quantos minutos o aviso vale (de 0 a 60). Servidor que nunca mexeu nisso fica com 5 minutos. Com 0, o aviso desliga. Quem pune várias vezes seguidas a mesma pessoa, sozinho, não vê o aviso: ele só aparece quando a punição anterior foi de outro moderador.

### Editar uma punição já aplicada

Errou o motivo ou deu um castigo longo demais? Corrija a punição sem tirar e aplicar outra. O que dá para mudar:

- **Motivo**: em qualquer punição (aviso, castigo, expulsão ou banimento). De 1 a 500 caracteres.
- **Duração**: só em castigo e em ban temporário que ainda estão valendo.

A nova duração conta **desde quando a punição foi aplicada**, não a partir de agora. Exemplo: um castigo de 1 hora aplicado às 14h, mudado para 2 horas, termina às 16h. Se a nova duração já tivesse acabado (ex.: mudar para 10 minutos um castigo aplicado há meia hora), o Delfus recusa e sugere tirar a punição com `/remover-silencio` ou `/remover-banimento`.

Os limites são os do Discord: castigo vai até 28 dias e ban temporário até 365 dias, com mínimo de 1 minuto. Num castigo, o Delfus reaplica o castigo no Discord antes de gravar a mudança. Se o Discord recusar (por exemplo, o membro saiu ou subiu de cargo), nada muda.

Toda alteração fica registrada: quem mudou, quando, por onde (Discord ou painel) e o valor de antes e de agora. O `/historico` e o painel marcam a punição como "(editado)", e o registro de ações publica a mudança.

**Pelo painel:** em **Punições > Histórico**, clique em **Editar** na linha da punição. O diálogo **Editar punição** mostra a duração de hoje e calcula o **Novo fim** enquanto você escolhe. Clique em **Salvar**. A marca **editado** ao lado do motivo abre a lista **Alterações da punição**.

**Pelo Discord:** use `/caso motivo` ou `/caso duracao`. Na opção `caso`, digite o nome do membro ou o número do caso e escolha na lista (punições recentes do servidor). A resposta aparece só para você e mostra o antes e o agora.

#### Quem pode alterar punições

Pelo Discord, quem altera precisa ter a mesma permissão de quem aplica aquele tipo de punição (Moderar membros, Expulsar membros ou Banir membros) e um cargo acima do membro punido.

Em **Quem pode alterar punições**, você pode restringir mais: escolha até 20 cargos, e só quem tem um deles, o dono do servidor e quem é Administrador alteram punições pelo Discord. Vazio, todo moderador altera. Pelo painel, quem tem acesso ao painel altera.

## Comandos

No Discord em português, os comandos aparecem com os nomes abaixo. Em outro idioma, aparecem com o nome em inglês (entre parênteses).

| Comando | O que faz |
| --- | --- |
| `/advertir` (`/warn`) | Adverte alguém, soma no contador, mostra a barra de progresso e dispara gatilhos automáticos ao bater o número configurado. |
| `/remover-advertencia` (`/unwarn`) | Remove uma advertência pela `id_advertencia` (vista no `/historico`) ou, sem ID, a mais recente. |
| `/historico` (`/warnlist`) | Mostra o histórico de punições, 5 por página. Ver o seu é livre; ver o de outra pessoa exige cargo maior que o dela. |
| `/silenciar` (`/mute`) | Silencia via castigo (timeout) do Discord. Duração opcional (ex.: `30s`, `5min`, `2h`); sem duração, vai no máximo de 28 dias. Pede confirmação. |
| `/remover-silencio` (`/unmute`) | Tira o silêncio. Avisa se a pessoa não estava silenciada. |
| `/banir` (`/ban`) | Bane. Duração opcional para ban temporário; sem ela, é permanente. Apaga as mensagens da pessoa do último dia; em `apagar_mensagens` você escolhe de 0 a 7 dias. Pede confirmação. |
| `/expulsar` (`/kick`) | Expulsa do servidor (a pessoa pode voltar com novo convite). Pede confirmação. |
| `/caso motivo` | Corrige o motivo de uma punição já aplicada. Veja [Editar uma punição já aplicada](#editar-uma-punicao-ja-aplicada). |
| `/caso duracao` | Corrige a duração de um castigo ou ban temporário em vigor. |

!!! note "Opções"
    Todos os comandos de punição pedem o **usuário**. O **motivo** é opcional, a não ser que você ligue "Exigir motivo nas punições" (aparece na DM, no histórico e no log). Ao escrever o motivo, os [motivos prontos](#motivos-prontos) do servidor aparecem como sugestão. A **duração** aceita segundos (`s`), minutos (`m`/`min`), horas (`h`), dias (`d`) e semanas (`w`). Número sem unidade vira segundos.

Para trancar canais, limpar mensagens, pôr modo lento ou tirar de uma vez quem acabou de entrar, veja [Comandos da equipe](comandos-equipe.md).

## Configuração

As punições rodam pelos comandos no Discord. O **comportamento** delas você ajusta no [Dashboard](https://admin.delfus.app), em **Segurança e Moderação > Punições**. A seção tem quatro abas:

- **Eficácia**: os números das punições do servidor.
- **Histórico**: cada punição aplicada, com os botões para editar, perdoar ou encerrar.
- **Defesas do bot**: o que as defesas automáticas fizeram e quando não conseguiram agir (veja [Filtros de mensagem](filtros-mensagem.md)).
- **Configuração**: as regras de punição, em cartões.

Na aba **Configuração**:

1. **Punição automática por avisos:** cadastre regras "quando chegar a X avisos → ação" (silenciar, expulsar, banir, dar ou tirar cargo).
2. **Validade dos avisos:** ative e defina o prazo (duração e unidade).
3. **Avisos e notificações:** **Exigir motivo nas punições**, **Enviar mensagem privada quando punido**, **Enviar mensagem no canal quando punido** e o **Canal de aviso das punições** (sem canal, nenhum aviso é enviado).
4. **Equipe:** **Cargos imunes**, **Quem pode alterar punições**, **Motivos prontos** (botão **Adicionar motivo**) e **Aviso de punição recente (minutos)**.
5. **Mensagens privadas por tipo de punição:** ligue ou desligue a DM e ajuste o texto de cada tipo.

Clique em **Salvar configurações** no fim da página. O bot passa a usar a configuração nova na hora.

O registro de ações (action log) fica em outra seção: **Segurança e Moderação > Registro de ações**.

!!! tip "Personalização"
    Dá pra customizar o embed de cada tipo de punição (título, cor, imagem, campos) usando variáveis como `{user}`, `{staff}`, `{reason}`, `{duration}` e `{guild}`.

## Exemplos

!!! example "Punição em escada, sem decidir caso a caso"
    Configure "3 warns → mute 1h", "5 warns → mute 12h", "7 warns → ban". A staff só usa `/advertir`; o Delfus escala a punição sozinho e mostra a barra de progresso a cada aviso. Ninguém precisa lembrar de cabeça qual é o próximo passo.

!!! example "Segunda chance automática"
    Ative a expiração em 30 dias. Quem passar um mês sem novas advertências tem o histórico zerado. Se a queda desfizer um cargo de "observação" dado por gatilho, o bot remove o cargo sozinho e reconhece o bom comportamento no canal de logs.

!!! example "Ban temporário com aviso e apelo"
    Rode `/banir`, escolha a pessoa, ponha `2h` na duração e "flood" no motivo, e confirme. Antes de sair do servidor, a pessoa recebe a DM com o motivo (e o botão **Solicitar apelo**, se os apelos estiverem ligados), as mensagens das últimas 24h dela somem, e você vê no resultado se a DM foi entregue.

## Perguntas frequentes

### Por que o silêncio "permanente" some depois de um tempo?
O `/silenciar` usa o castigo (timeout) do Discord, com teto de 28 dias. Um mute sem duração vira 28 dias. Para algo realmente permanente, use um cargo de "mutado" via gatilho de cargo, ou um ban.

### Posso usar `2d` ou `1w` na duração?
Pode. O campo aceita segundos (`s`), minutos (`m`/`min`), horas (`h`), dias (`d`) e semanas (`w`), tipo `30s`, `5min`, `2h`, `2d`. Número sem unidade é lido como segundos. O castigo continua limitado a 28 dias pelo Discord.

### A DM diz "DMs fechadas". A punição valeu mesmo assim?
Valeu. A DM é independente da punição. Se a pessoa bloqueia DMs, o bot só registra isso e segue com o kick ou ban normalmente.

### O `/remover-advertencia` remove qual advertência?
Com o `id_advertencia` (visto no `/historico`), remove aquela específica; sem ID, remove a mais recente. Nos dois casos a contagem é atualizada e fica tudo registrado.

### Corrigi a duração. Por que a punição acabou antes do que eu esperava?
A nova duração conta desde a aplicação, não a partir da correção. Um castigo aplicado há 40 minutos e mudado para 1 hora termina daqui a 20 minutos. O painel mostra o **Novo fim** antes de salvar.

### Dá para mudar o tipo da punição (de castigo para ban, por exemplo)?
Não. A edição muda só o motivo e a duração. Para trocar o tipo, tire a punição e aplique outra.

### Cargo imune protege contra tudo?
Contra os comandos de punição e as defesas automáticas, sim: a mensagem problemática ainda é apagada, mas a pessoa não é punida. O [Anti-nuke](equipe-invadida.md) é a exceção e age mesmo contra cargos imunes.

### O aviso de punição recente me atrapalha. Dá para desligar?
Dá. Em **Punições > Configuração**, no cartão **Equipe**, ponha 0 em **Aviso de punição recente (minutos)** e salve.

!!! tip "Dica"
    Combine **gatilhos** com **expiração de warns**: monte a escada (3 → mute, 5 → ban) e ative a expiração em 30 dias. A staff só precisa advertir, a punição fica consistente e quem se comporta ganha histórico limpo, incluindo a remoção automática de cargos de "observação" quando a contagem cai.

Veja também: [Comandos da equipe](comandos-equipe.md), [Filtros de mensagem](filtros-mensagem.md), [Anti-nuke](equipe-invadida.md), [Anti-raid](anti-raid.md), [Gestão de equipe](equipe.md).
