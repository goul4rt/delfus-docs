---
description: "Como o anti-raid do Delfus detecta golpes em massa no seu servidor Discord: reconhecimento de imagem, flood, sensibilidade e punições automáticas."
---

# Anti-raid

O Anti-raid do Delfus bloqueia ataques de golpe em massa: dezenas de contas despejando a mesma arte ("sorteio do MrBeast", "código promocional de crypto", "resgate seu prêmio em USDT") em vários canais do seu servidor Discord. Ele detecta, apaga a mensagem, pune o autor, limpa o rastro e avisa a moderação. Automático, em segundos.

No painel, ele se chama **Golpes em imagem** e fica em **Proteções > Golpes em imagem**. Não confunda com o [Modo raid](modo-raid.md): o anti-raid olha as **mensagens** (golpe em imagem e spam de imagens), e o modo raid olha as **entradas** no servidor, pausando convites e protegendo canais enquanto a onda de contas dura.

![Configuração do anti-raid no painel do Delfus](../assets/dashboard/anti-raid.webp){ .dx-shot width="1200" height="1227" fetchpriority=high }

*Configuração do anti-raid no [Dashboard](https://admin.delfus.app) (exemplo com dados de demonstração).*

## Como funciona

Quando alguém posta uma mensagem com imagem num servidor com o Anti-raid ligado, o bot analisa a imagem. Ele roda checagens em ordem, das mais leves para as mais pesadas, e para na primeira que confirmar um golpe.

São três:

- **Reincidência.** Ao pegar alguém, o bot marca a pessoa como golpista por alguns minutos. Nesse tempo, as próximas imagens dela são apagadas na hora, sem reanálise. Evita que ela continue espalhando durante a punição.
- **Spam de imagens.** Se a mesma pessoa posta imagem em vários canais em poucos segundos, o bot trata como ataque (detalhes abaixo). Vem desligado.
- **Imagem conhecida.** A camada principal. O bot compara a imagem com prints de golpes que já circularam. Se bater, é golpe.

Na tela, **O que ele pega** lista os golpes que ele reconhece: **Sorteio falso do MrBeast**, **Cripto e airdrop**, **Cassino com código promocional**, **QR code de golpe** e **Nitro falso**.

!!! example "Exemplo"
    Alguém entra no servidor e posta um print de "sorteio oficial do MrBeast: resgate seus 5 BTC". O Delfus reconhece a arte do golpe, apaga a mensagem na hora e bane o autor, antes que mais alguém clique no link.

### Spam de imagens e várias contas pegas

Com **Spam de imagens** ligado, o bot mede o ritmo de envio numa janela curta e reage a dois cenários:

- **Uma pessoa espalhando imagens.** Se a mesma conta posta imagem em vários canais diferentes em poucos segundos, que é como contas de spam agem, é ataque. Você escolhe o que acontece com ela e se o bot limpa o que ela mandou. Só mensagens com imagem contam: spam de texto fica com os [Filtros de mensagem](filtros-mensagem.md).
- **Várias contas pegas.** Quando contas diferentes são pegas (por golpe ou spam) em 10 minutos, o bot pisa no freio com cuidado: liga o modo lento no canal e chama a moderação. Ninguém é punido por isso. Se o [Modo raid](modo-raid.md) estiver com **Enxame de golpes** ligado, ele liga junto.

### Aprendizado contínuo

Quando aparece uma arte de golpe nova que o bot ainda não conhece, ele tenta aprender com ela sem travar a resposta ao usuário.

Em segundo plano, o bot lê o texto da imagem (OCR) e procura sinais típicos de golpe. Para não errar, ele só considera golpe quando vários sinais aparecem juntos.

Ao reconhecer o padrão, ele memoriza a arte para sempre. A primeira mensagem com uma arte nova pode escapar, mas na próxima vez o bot barra na hora.

!!! note "Importante"
    Essa leitura de texto serve só para aprender. Ela não pune a mensagem atual. Quem pune são as camadas rápidas de reconhecimento de imagem e de velocidade.

### O que acontece quando um ataque é confirmado

Assim que qualquer camada confirma o golpe, o bot, em sequência:

1. **Apaga** a mensagem.
2. **Marca o autor como golpista por alguns minutos**, para apagar o que ele postar nesse intervalo.
3. **Aplica a punição** configurada, se a proteção estiver em **Agindo**: advertir, silenciar, expulsar ou banir. Em **Avisando**, ninguém é punido.
4. **Avisa o canal de moderação**: qual módulo disparou, quem foi punido, qual ação e o motivo.
5. **Limpa o rastro**: varre os canais e apaga tudo que aquele usuário postou nos últimos 10 minutos.

!!! tip "Erra pro lado seguro"
    Se qualquer etapa falhar (download da imagem, leitura, cache indisponível), o bot prefere deixar passar a punir por engano. E ele só pune quem está abaixo do cargo dele na hierarquia. Alguém acima do bot não é tocado.

## Comandos

O Anti-raid não tem comandos de barra. Ele age sozinho sobre as mensagens dos canais. Toda a configuração é feita pelo painel.

## Configuração

Tudo pelo Dashboard, em [admin.delfus.app](https://admin.delfus.app), em **Proteções > Golpes em imagem**. Ajuste e clique em **Salvar**. Para desligar tudo de uma vez e apagar os ajustes, use **Remover** (o Delfus pede confirmação: **Remover Golpes em imagem?**).

**Modo de Golpes em imagem**

- **Desligada:** não olha as imagens.
- **Avisando:** apaga o golpe e avisa a equipe no canal de alerta. Ninguém é punido.
- **Agindo:** apaga o golpe, aplica a punição escolhida e avisa a equipe.

**Canal de alerta:** onde a moderação recebe os avisos. Obrigatório para salvar: sem ele, o Delfus não tem onde avisar a equipe. Use um canal só da staff. Sem canal escolhido, o botão **Criar #delfus-logs** cria um.

Depois vêm as seções da tela:

- **Avisos:** o **Canal de alerta** e o **Motivo (opcional)**, texto que aparece no aviso e no histórico de punições. Vazio, o bot usa um padrão.
- **Punição** (só em **Agindo**): o que fazer com quem manda o golpe: **Dar advertência**, **Silenciar** (com **Silenciar por**, até 28 dias), **Expulsar** ou **Banir**. A imagem é apagada em todos os casos.
- **Como reconhece:**
    - **Sensibilidade:** **Leve**, **Padrão** ou **Rígido**. Rígido pega mais golpes, mas às vezes pega imagem inocente; Leve erra menos e deixa passar variações. Em **Ajuste fino**, a **Margem de semelhança** dá o número exato (padrão 12): quanto menor, mais sensível.
    - **Mínimo de imagens:** de 1 a 10. Golpes costumam vir com várias imagens juntas. Com 2, uma imagem sozinha nunca conta.
- **Spam de imagens:** **Ligar o spam de imagens**, **Canais diferentes** e **Em quantos segundos**, o que fazer com quem faz spam (**Não punir, só avisar a equipe**, **Dar advertência**, **Silenciar**, **Expulsar** ou **Banir**) e a **Limpeza**: **Apagar a mensagem detectada**, **Limpar mensagens recentes** (com a **Janela da limpeza**) e **Apagar as próximas mensagens por** (0 desliga).
- **Várias contas pegas:** só vale com o spam de imagens ligado. **Contas pegas** em 10 minutos para contar como ataque em grupo, e o **Modo lento no canal** (0 deixa só o aviso).

## Exemplos

!!! example "Servidor grande, proteção firme"
    Escolha **Agindo**, a punição **Banir**, a sensibilidade **Padrão** e aponte o **Canal de alerta** para a staff. Todo print do "sorteio do MrBeast" é apagado e o autor banido na hora, com o registro caindo no canal da moderação.

!!! example "Modo cauteloso, sem banir na hora"
    Prefere revisar antes? Comece em **Avisando**: o golpe é apagado e a equipe é avisada, sem punir ninguém. Quando confiar, passe para **Agindo** com **Silenciar** por 10 minutos, tempo de a moderação conferir o alerta e decidir se bane à mão.

!!! example "Servidor de artes/memes"
    Se membros legítimos postam imagens parecidas com golpes, escolha a sensibilidade **Leve** e suba o **Mínimo de imagens** para 2. O bot fica mais tolerante e foca só nos ataques óbvios.

## Requisitos

Para agir, o bot precisa das permissões certas:

- **Gerenciar mensagens:** para apagar o golpe e limpar o rastro.
- **Banir** e/ou **Expulsar membros:** conforme a punição escolhida.
- **Moderar membros (timeout):** se a punição for silenciar.
- **Gerenciar canais:** para ligar o modo lento quando várias contas são pegas.

Além disso, o cargo do bot precisa estar acima dos membros que ele vai punir, e o **Canal de alerta** precisa estar configurado.

## Perguntas frequentes

### Funciona com qualquer imagem ou só com golpes conhecidos?
Ele já vem com uma base de golpes de referência e barra qualquer imagem parecida. Artes totalmente novas podem passar na primeira vez, mas o bot lê o texto delas em segundo plano e, ao reconhecer o padrão, memoriza a arte para barrar na hora depois.

### O bot pode banir um membro de boa-fé por engano?
É raro: na dúvida, ele deixa passar. Todo bloqueio fica registrado no canal de alerta, então dá para revisar e reverter à mão. Se aparecerem muitos falsos positivos, escolha a sensibilidade **Leve**.

### Ele bane todo mundo numa invasão de contas novas?
Não. Quando várias contas são pegas ao mesmo tempo, ele só liga o modo lento no canal e avisa a moderação. A punição vale para cada conta pega por golpe ou spam, conforme o que você escolheu. Para segurar a entrada de muitas contas de uma vez, use o [Modo raid](modo-raid.md).

### Por que o golpe sumiu de vários canais, não só do que eu vi?
Ao pegar o golpista, o bot varre os canais e apaga o que ele postou nos últimos minutos, removendo o que já tinha espalhado antes de ser pego.

!!! tip "Dica"
    Aponte o **Canal de alerta** para um canal exclusivo da moderação e fique de olho nele. É por ali que cada bloqueio e alerta chega, o que te deixa confirmar ataques, revisar rápido e reverter na mão caso um membro legítimo seja afetado.

Veja também: [Modo raid](modo-raid.md), [Anti-invite](anti-invite.md), [Honeypot](honeypot.md), [Backups](backup.md).
