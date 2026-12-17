---
description: "Modo raid do Delfus para Discord: quando entram muitas contas de uma vez, pausa os convites, trata quem entra, protege os canais e volta ao normal sozinho."
---

# Modo raid

Um raid é quando dezenas de contas entram no seu servidor Discord de uma vez para floodar, divulgar ou assustar. O modo raid do Delfus é um estado de emergência: enquanto ele dura, o bot pausa os convites, trata quem entra, põe modo lento ou tranca os canais que você escolheu e avisa a equipe. Quando a onda passa, ele devolve tudo ao que era, sozinho.

Fica no [Dashboard](https://admin.delfus.app), em **Proteções > Modo raid**, e no comando `/anti-raid`.

!!! note "Modo raid e Ataques e golpes são coisas diferentes"
    A aba **Ataques e golpes** ([Anti-raid](anti-raid.md)) olha as **mensagens**: reconhece arte de golpe e flood de imagens. O **modo raid** olha as **entradas** no servidor e segura a porta enquanto a onda dura. Os dois podem trabalhar juntos.

## Como funciona

### Quando entra

O modo raid liga de três jeitos:

- **Por número de entradas.** Você escolhe quantas contas, em quantos segundos. Ao alcançar a quantidade, o modo liga.
- **Pelo aviso do Discord.** O próprio Discord marca quando detecta um raid no servidor. Com **Aviso de raid do Discord** ligado, esse aviso também liga o modo.
- **Pelo enxame de golpes.** Com **Enxame de golpes** ligado, quando a proteção **Ataques e golpes** trava um enxame de contas mandando golpe, o modo raid liga junto.

E você sempre pode ligar à mão, pelo painel (**Ligar agora**) ou pelo comando `/anti-raid ativar`. Ligar à mão funciona mesmo com o modo automático desligado ou só observando.

Para ajudar a escolher o número, a tela olha as entradas do último mês e sugere um valor: o triplo de um minuto movimentado normal do seu servidor, nunca menos de 10 entradas em 60 segundos. Clique em **Usar a sugestão** para preencher.

### Enquanto dura

Cada resposta tem a sua chave:

- **Pausar os convites:** ninguém entra por convite até o modo sair. O Discord aceita uma pausa de no máximo 24 horas. Se você já tinha pausado os convites por mais tempo, o Delfus não encurta.
- **Quem entrar durante o raid:** **Só contar e avisar a equipe**, **Castigo**, **Expulsar** ou **Banir por um tempo**. Com **Mandar mensagem direta antes**, a pessoa recebe uma explicação de que o servidor está sob ataque e pode tentar de novo em alguns minutos.
- **Modo lento:** segundos entre mensagens nos canais que você escolher (0 = não mexe). Canal que já tem modo lento igual ou maior fica como está.
- **Trancar os canais:** ninguém fora da equipe manda mensagem nos canais escolhidos até o modo sair. O canal recebe um aviso dizendo até quando fica trancado.

Você escolhe até 25 canais para o modo lento e a trava. O modo raid não mexe em canal fora dessa lista.

A ação em quem entra vale só para quem entra **depois** que o modo liga. Bots que entram nunca levam castigo nem banimento: no máximo são expulsos.

### Quando sai

O modo raid desliga sozinho em dois casos:

- **Calmaria:** passaram os minutos que você escolheu sem nova onda de entradas.
- **Duração máxima:** passou o tempo máximo, mesmo que a onda continue. Se precisar, ligue de novo com `/anti-raid ativar`.

Ou quando alguém encerra: pelo botão **Encerrar modo raid** no alerta, por **Encerrar agora** no painel ou por `/anti-raid encerrar`.

Ao sair, o Delfus devolve convites, modo lento e travas ao que eram e manda um resumo para a equipe: quanto durou, quantas contas entraram e quantas foram barradas. Depois de encerrar à mão, o modo automático espera o mesmo tempo da calmaria antes de poder ligar de novo.

Se alguém mudou a pausa de convites no meio do raid, o Delfus não mexe nos convites na saída e avisa no resumo.

### Banir quem entrou na onda

O resumo do fim traz o botão **Banir quem entrou na onda**. Ele oferece só as contas que entraram durante a onda, não quem chegou depois, na calmaria. Você escolhe entre banir só quem ainda está no servidor ou incluir quem já saiu (o banimento impede que essas contas voltem). Tudo pede confirmação, e só quem tem **Banir Membros** pode usar.

### O alerta

O Delfus avisa a equipe quando o modo liga, quando teria ligado (só observando) e quando sai. O alerta de início traz o motivo, o que foi feito, quando o modo sai e o botão **Encerrar modo raid**. Se algo não deu certo (por exemplo, faltou permissão para pausar os convites), o alerta diz o quê e por quê.

O alerta vai para o canal de alerta do modo raid. Sem ele, vai para o canal de alerta das proteções. Sem nenhum dos dois, vai por mensagem direta ao dono do servidor. O canal de sistema do servidor nunca é usado.

### Só observar

Em **Só observar**, o Delfus não faz nada no servidor: ele só avisa a equipe quando teria entrado em modo raid ("Eu teria ligado o modo raid agora: ..."). Serve para ver se o número escolhido combina com o ritmo do seu servidor antes de deixar o bot agir. Para agir de verdade, escolha **Agir de verdade** e salve. Antes de gravar, o Delfus mostra a lista do que vai fazer (**Armar o modo raid?**).

### Observando por padrão

O modo raid automático já vem ligado, em observação silenciosa. Num servidor que nunca salvou esta tela, o Delfus conta as ondas de entrada com o gatilho padrão (10 entradas em 60 segundos) e só anota quando teria entrado em modo raid. Os convites não são pausados, nenhum canal é trancado, ninguém que entra é tratado e ninguém é avisado. Ligar à mão, por **Ligar agora** ou `/anti-raid ativar`, funciona sempre, como de costume.

Na tela, o selo diz **Observando por padrão**, e o cartão mostra **O que ele teria feito nos últimos 7 dias** ("Teria entrado em modo raid"). O `/anti-raid status` também diz que a detecção automática está observando por padrão, em silêncio. Nesse modo, o Delfus não anota quem entrou: só que houve a onda.

Quando quiser mudar, o cartão tem três caminhos:

- **Receber os avisos:** escolha um canal, de preferência privado da equipe, e clique em **Salvar e receber os avisos**. O Delfus continua sem mudar nada no servidor, mas avisa a equipe a cada vez que teria ligado o modo raid. O selo passa a **Avisando, sem agir**.
- **Passar a agir:** o Delfus entra em modo raid sozinho quando a onda bater no número e faz o que está em **Enquanto dura**. Antes de gravar, ele mostra tudo o que vai fazer (**Armar o modo raid?**).
- **Desligar a observação:** o Delfus para de contar as entradas, e a tela deixa de mostrar o que ele teria feito. Dá para ligar de novo quando quiser.

Se você mudar qualquer ajuste da tela e salvar, o modo raid sai do padrão e passa a seguir o que você salvou. Para desfazer, use **Voltar ao padrão**, no fim da tela: ele apaga os seus ajustes e o Delfus volta a só contar, sem avisar ninguém. Se houver um modo raid em curso, ele é encerrado na hora, e convites e canais voltam ao que eram.

### O que o modo raid não faz

- Não pune quem entrou **antes** de o modo ligar. Para essas contas, use o botão **Banir quem entrou na onda** ou o comando `/recentes` ([Comandos da equipe](comandos-equipe.md)).
- Não apaga mensagens. Para isso, existem os [Filtros de mensagem](filtros-mensagem.md) e a proteção [Ataques e golpes](anti-raid.md).
- Não mexe em canal fora da lista que você escolheu.
- Não fica ligado para sempre: sai pela calmaria ou pela duração máxima.

## Comandos

| Comando | O que faz |
| --- | --- |
| `/anti-raid ativar` | Põe o servidor em modo raid agora, com a configuração salva. Aceita um `motivo`, mostrado no alerta para a equipe. |
| `/anti-raid encerrar` | Desliga o modo raid e devolve convites e canais ao que eram. O resumo vai para o canal de alerta. |
| `/anti-raid status` | Mostra se o modo raid está ligado, desde quando, quantas contas entraram e foram barradas, onde há modo lento e quando ele sai sozinho. |

O comando é só para quem tem a permissão **Gerenciar Servidor**.

## Configuração

Abra o [Dashboard](https://admin.delfus.app) e vá em **Proteções > Modo raid**.

Se você nunca salvou esta tela, o modo automático já está observando por padrão: conta as ondas de entrada sem avisar ninguém e sem mudar nada no servidor (veja [Observando por padrão](#observando-por-padrao)). Ele só age depois que você escolhe **Passar a agir**, ou **Agir de verdade** e salva.

A tela tem estas partes:

- **Estado agora:** **Tudo calmo** ou **Em modo raid**. Durante o raid, mostra desde quando, quantas contas entraram e foram barradas, convites e canais afetados, **O que não deu para fazer** e quando o modo sai. Daqui você usa **Ligar agora** e **Encerrar agora**. Depois de um raid, aparece o **Último modo raid**, com o link **Ver o que o Delfus fez**.
- **Ligar e o modo:** a chave **Ligar o modo raid automático** e a escolha entre **Só observar** e **Agir de verdade**.
- **Quando entra:** **Entradas**, **Em até** (de 10 a 300 segundos), a sugestão a partir do seu histórico, **Aviso de raid do Discord** e **Enxame de golpes**.
- **Enquanto dura:** **Pausar os convites**, **Quem entrar durante o raid**, **Modo lento** (até 21.600 segundos, 6 horas), **Trancar os canais** e a lista de canais.
- **Quando sai:** **Calmaria** (de 2 a 120 minutos, e não mais que a duração máxima) e **Duração máxima** (de 5 a 1.440 minutos, 24 horas).
- **Alerta:** o canal de alerta do modo raid e o **Cargo a marcar no alerta de início**.

Se o modo já está armado e você deixa a resposta mais dura (ação mais forte em quem entra, trava, modo lento, número de entradas menor), o Delfus pede confirmação de novo (**Aumentar o que o modo raid faz?**).

## Exemplos

!!! example "Começar observando"
    O modo raid já começa observando por padrão. Para ver cada vez que ele teria ligado, clique em **Receber os avisos** e escolha um canal da equipe. Depois, clique em **Usar a sugestão** e salve, para ajustar o número ao ritmo do seu servidor. Se em algumas semanas o aviso "teria ligado" só aparecer em ataques de verdade, passe para **Agir de verdade**.

!!! example "Servidor grande, resposta firme"
    Em **Agir de verdade**: **Pausar os convites** ligado, **Quem entrar durante o raid** em **Expulsar** com mensagem direta, modo lento de 30 segundos e **Trancar os canais** no #geral e no #mídia. Quando a onda passa, tudo volta sozinho e a equipe recebe o resumo.

!!! example "Ataque acontecendo agora"
    Alguém da equipe roda `/anti-raid ativar motivo:contas novas floodando o geral`. Os convites param na hora e os canais da lista ganham modo lento e trava. Quando a situação acalmar, `/anti-raid encerrar` devolve tudo, e o botão **Banir quem entrou na onda** cuida das contas que já tinham entrado.

## Requisitos

O bot precisa das permissões de cada resposta que você ligar:

- **Gerenciar Servidor:** para pausar e liberar os convites.
- **Gerenciar Canais:** para o modo lento.
- **Gerenciar Canais** e **Gerenciar Permissões** nos canais da lista: para trancar e destrancar.
- **Moderar Membros**, **Expulsar Membros** ou **Banir Membros:** conforme a ação em quem entra e o botão de banir a onda.
- **Enviar Mensagens** no canal de alerta.

Se faltar alguma, o modo raid faz o resto e diz no alerta e em **Estado agora** o que não conseguiu.

## Perguntas frequentes

### Um sorteio ou parceria trouxe muita gente de uma vez. O modo raid vai barrar todo mundo?
Pode ligar, se o número de entradas for alcançado. Por isso existe o **Só observar** e a sugestão a partir do histórico do seu servidor. Em dia de evento, você também pode encerrar com um clique, e a ação padrão em quem entra é só contar e avisar a equipe.

### E se o bot reiniciar no meio do raid?
O Delfus retoma o modo raid de onde parou e devolve convites e canais na saída, como de costume.

### Quem entrou antes do modo ligar é punido?
Não automaticamente. Use o botão **Banir quem entrou na onda** no resumo do fim ou o `/recentes`.

### Os convites ficam pausados para sempre se algo der errado?
Não. A pausa de convites e a trava dos canais têm prazo de segurança próprio e voltam sozinhas mesmo que o modo raid se perca.

!!! tip "Dica"
    Escolha um canal de alerta só da equipe e marque um cargo de moderação no alerta de início. Num raid, os primeiros minutos contam, e o botão **Encerrar modo raid** fica ali mesmo, na mensagem.

Veja também: [Anti-raid](anti-raid.md), [Equipe invadida](equipe-invadida.md), [Comandos da equipe](comandos-equipe.md), [Filtros de mensagem](filtros-mensagem.md).
