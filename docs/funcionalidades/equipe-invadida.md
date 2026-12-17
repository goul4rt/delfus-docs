---
description: "Proteção contra equipe invadida do Delfus para Discord: se um moderador ou bot começa a apagar canais, banir em massa ou dar Administrador, o Delfus avisa na hora e pode tirar os cargos dele."
---

# Equipe invadida

Às vezes o perigo vem de dentro: a conta de um moderador é invadida, um bot malicioso ganha permissão ou alguém de saída resolve apagar canais e banir todo mundo. A proteção **Equipe invadida** do Delfus conta o que cada pessoa da equipe apaga, bane, expulsa e concede. Quem passar do limite pode perder os cargos com poder na hora, e você fica sabendo no mesmo instante, com um botão para desfazer.

Fica no [Dashboard](https://admin.delfus.app), em **Proteções > Equipe invadida**. Em outros bots essa proteção costuma se chamar "anti-nuke".

## Como funciona

O Delfus acompanha o registro de auditoria do Discord, onde fica anotado quem fez cada ação no servidor. Para cada pessoa ou bot da equipe, ele conta as ações de cada tipo num intervalo de tempo. Ao alcançar o limite de um tipo, ele responde.

### O que é contado

| Tipo | O que conta |
| --- | --- |
| **Canais apagados** | Canal ou categoria apagados. |
| **Cargos apagados** | Cargo apagado. |
| **Banimentos** | Conta também os feitos pelos comandos do Delfus, em nome de quem usou. O limite é alto de propósito: servidor grande bane bastante no dia a dia. |
| **Expulsões** | Conta também as feitas pelos comandos do Delfus. O limite é alto de propósito, como no banimento. |
| **Limpeza de inativos** | A limpeza do Discord que expulsa de uma vez todo mundo que está inativo. |
| **Webhooks criados** | Quem invade costuma criar vários para espalhar spam. |
| **Canais criados** | Invasão costuma vir com dezenas de canais de propaganda. |
| **Permissões perigosas dadas** | Cargo criado ou editado com Administrador, Gerenciar Servidor, Gerenciar Cargos, Gerenciar Canais, Banir, Expulsar ou Gerenciar Webhooks, ou alguém recebendo um cargo assim. Cargo de integração de bot não conta. |
| **Bots adicionados** | Bot novo no servidor. Vem desligado: quem testa bots com frequência dispararia à toa. |

Cada tipo tem a sua chave, a **Quantidade** e o intervalo **Em até**. A tela já vem com limites folgados para o uso normal de uma equipe; ajuste ao ritmo do seu servidor.

O banimento em massa de quem entrou numa onda (pelo [Modo raid](modo-raid.md) ou pelo `/recentes`) conta como uma ação só. E, enquanto o servidor está em modo raid, banimentos e expulsões não são contados.

### Quem não é contado

- O dono do servidor.
- O próprio Delfus.
- As pessoas, bots e cargos da lista **Quem não é contado** (até 20 pessoas e bots).
- Quem foi marcado como autorizado no alerta, por 1 hora.

Cargo imune da [moderação](moderacao.md) não livra ninguém daqui: a proteção vale também para moderadores com cargo imune.

### O que o Delfus faz ao disparar

- **Tirar os cargos com poder:** tira os cargos com permissão perigosa que estão abaixo do cargo do Delfus. Antes de tirar, ele guarda a lista desses cargos por 7 dias, para poder devolver. A pessoa recebe um aviso por mensagem direta.
- **Expulsar bot:** se quem passou do limite for um bot abaixo do cargo do Delfus, ele é expulso. Vem desligado.
- **Avisar o dono por mensagem direta.** Se nenhum canal receber o alerta, o dono recebe mesmo com isto desligado.

Depois de responder, o Delfus não avisa de novo sobre a mesma pessoa nos 5 minutos seguintes.

### O alerta e os botões

O alerta diz quem fez o quê, em quanto tempo, quais cargos foram tirados (ou o que não deu para tirar, e por quê) e quando foi o último backup do servidor. Ele traz botões:

- **Devolver cargos:** devolve os cargos que o Delfus tirou. Vale por 7 dias.
- **Foi autorizado:** devolve os cargos e deixa a pessoa 1 hora sem ser contada. Use quando a ação era legítima, como uma faxina de canais combinada.
- **Confiar neste bot (permanente):** aparece quando quem disparou foi um bot. Põe o bot na lista de confiança de vez. Para tirar, use o painel.
- **Abrir backups:** atalho para restaurar o que foi apagado.

Só o dono do servidor e quem tem Administrador usa esses botões. A pessoa de quem o alerta fala não pode revisar o próprio alerta: outra pessoa da administração precisa fazer isso.

O alerta vai para o canal de alerta desta proteção. Sem ele, vai para o canal de alerta da proteção **Ataques e golpes**. Sem nenhum dos dois, vai por mensagem direta ao dono, sem botões. O canal de sistema do servidor nunca é usado.

### Só observar ou Agir

Em **Só observar**, ninguém perde cargo: o Delfus só avisa o que teria feito ("No modo ativo, eu teria tirado dele: ..."). Em **Agir**, ele tira os cargos e expulsa bots, conforme o que você ligou. Para passar a agir, o Delfus pede confirmação (**Passar a agir?**) e lista o que vai fazer.

### Observando por padrão

A proteção já vem ligada, em observação silenciosa. Num servidor que nunca salvou esta tela, o Delfus conta as ações da equipe com os limites padrão e só anota quem teria passado do limite. Ninguém perde cargo, nenhum bot é expulso e o dono não recebe mensagem. O dono do servidor e o próprio Delfus não são contados.

Na tela, o selo diz **Observando por padrão**, e o cartão mostra **O que ele teria feito nos últimos 7 dias**, por tipo de ação (canais apagados, banimentos...). Nesse modo, o Delfus anota quem fez a ação, o tipo e a hora, e apaga essas anotações depois de 30 dias.

Quando quiser mudar, o cartão tem três caminhos:

- **Receber os avisos:** escolha um canal, de preferência privado da equipe, e clique em **Salvar e receber os avisos**. Ninguém perde cargo, mas a equipe recebe um aviso a cada vez que o Delfus teria agido. O estado passa a **Avisando, sem agir**.
- **Passar a agir:** quem passar do limite perde os cargos com poder, e o alerta traz o botão para devolver. O botão fica travado enquanto o Delfus confere as permissões dele, ou se faltar **Gerenciar Cargos**.
- **Desligar a observação:** o Delfus para de contar, e a tela deixa de mostrar o que ele teria feito. Dá para ligar de novo quando quiser.

Se você mudar qualquer ajuste da tela e salvar, a proteção sai do padrão e passa a seguir o que você salvou. Para desfazer, use **Voltar ao padrão**, no fim da tela: ele apaga os seus ajustes e o Delfus volta a só contar, sem avisar ninguém. Como no resto da tela, só o dono do servidor ou quem tem Administrador usa esses botões; os outros veem tudo, mas não mudam nada.

### O que o Delfus consegue e não consegue parar

O Delfus só consegue parar quem está **abaixo** do cargo dele. Quem tem um cargo acima do dele, ou o dono do servidor, não pode ser parado. Por isso a tela abre com o cartão **O que o Delfus consegue fazer aqui**, que mostra:

- as permissões do Delfus: **Ver Registro de Auditoria** (sem ela, ele não fica sabendo de nada, nem para avisar), **Gerenciar Cargos** (para tirar cargos) e **Expulsar Membros** (para expulsar bot);
- os cargos com poder que estão acima do cargo dele, que ele não consegue tirar;
- quantas pessoas têm Administrador, fora o dono e o Delfus;
- quando foi o último backup do servidor.

O selo diz **Pronto para agir** ou **Só dá para observar**. Sem **Ver Registro de Auditoria** ou **Gerenciar Cargos**, a opção **Agir** fica travada.

### O que o Delfus não faz

- Não desfaz o estrago: canais e cargos apagados não voltam sozinhos. Para isso, use os [Backups](backup.md).
- Não para o dono do servidor nem quem está acima do cargo dele.
- Não tira cargos sem antes guardar a lista: se não conseguir guardar, não tira nada.
- Não devolve cargos depois de 7 dias.

## Comandos

Esta proteção não tem comando de barra. Ela age sozinha, e a revisão é pelos botões do alerta.

## Configuração

Abra o [Dashboard](https://admin.delfus.app) e vá em **Proteções > Equipe invadida**. Só o dono do servidor ou quem tem Administrador consegue salvar esta tela: quem tem só Gerenciar Servidor é justamente quem a proteção vigia.

Se você nunca salvou esta tela, a proteção já está observando por padrão: conta as ações da equipe sem tirar cargo e sem avisar ninguém (veja [Observando por padrão](#observando-por-padrao)). O Delfus só tira cargos ou expulsa bots depois que você escolhe **Passar a agir**, ou **Agir** e salva.

A tela tem estas partes:

1. **O que o Delfus consegue fazer aqui:** o diagnóstico acima.
2. **Ligar a proteção contra equipe invadida** e a escolha entre **Só observar** e **Agir**.
3. **Limites:** os nove tipos, cada um com chave, quantidade e intervalo.
4. **O que o Delfus faz ao disparar:** **Tirar os cargos com poder**, **Expulsar bot** e **Avisar o dono por mensagem direta**.
5. **Canal de alerta.**
6. **Quem não é contado:** pessoas e bots (pelo **Adicionar pessoa ou bot pelo ID**) e cargos de confiança. Para copiar um ID, ligue o Modo Desenvolvedor do Discord e clique com o botão direito na pessoa ou no bot. Vários de uma vez: separe por espaço ou vírgula.

## Exemplos

!!! example "A conta de um moderador foi invadida"
    Com a proteção em **Agir**, a conta invadida começa a apagar canais. Ao alcançar o limite, o Delfus tira os cargos de moderação dela e avisa o dono na hora. A equipe abre o alerta, confere o que foi apagado e usa **Abrir backups** para restaurar.

!!! example "Bot de salas temporárias disparando à toa"
    Um bot que cria e apaga canais de voz o dia todo apareceu no alerta. Clique em **Confiar neste bot (permanente)**: ele vai para a lista de confiança e não é mais contado.

!!! example "Faxina combinada"
    Um administrador avisou que ia apagar canais antigos e o Delfus tirou os cargos dele no meio. O dono clica em **Foi autorizado**: os cargos voltam e o administrador tem 1 hora para terminar sem ser contado.

## Requisitos

- **Ver Registro de Auditoria:** obrigatória. Sem ela, o Delfus não fica sabendo de nada.
- **Gerenciar Cargos:** para tirar e devolver cargos.
- **Expulsar Membros:** para expulsar bot, se você ligar essa resposta.
- **Enviar Mensagens** no canal de alerta.
- O cargo do Delfus **acima** dos cargos da equipe que ele deve conseguir parar. Arraste o cargo dele para cima em Configurações do servidor > Cargos.

## Perguntas frequentes

### O Delfus pode tirar os cargos de um administrador?
Só se o cargo do administrador estiver abaixo do cargo do Delfus. A tela lista os cargos com poder que estão acima dele. Administrador é o caso mais comum de não dar para parar: deixe só com quem precisa.

### Um moderador perdeu os cargos por engano. E agora?
O dono ou outro administrador clica em **Devolver cargos** ou **Foi autorizado** no alerta, em até 7 dias.

### Ele restaura os canais apagados?
Não. Ele para quem está apagando e avisa você. Para restaurar, use os [Backups](backup.md). Por isso o alerta mostra quando foi o último backup.

### Os banimentos feitos pelos comandos do Delfus contam?
Contam, em nome de quem usou o comando. Por isso o limite de banimentos e expulsões vem alto.

!!! tip "Dica"
    A proteção já começa observando. Antes de passar para **Agir**, confira o que ela contou nas primeiras semanas e ponha na lista de confiança os bots que criam ou apagam canais por função (salas temporárias, tickets, backup).

Veja também: [Backups](backup.md), [Gestão de equipe](equipe.md), [Modo raid](modo-raid.md), [Moderação e punições](moderacao.md).
