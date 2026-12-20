---
description: "Como o anti-invite do Delfus apaga convites de outros servidores Discord na hora: exceções por cargo e canal, avisos, logs e punições automáticas."
---

# Anti-invite

Bloqueia quem entra no seu servidor Discord só pra postar `discord.gg` e roubar seus membros. O Anti-invite do Delfus apaga a mensagem na hora e pune o autor, sem você precisar vigiar o chat.

Ele distingue os seus convites dos de fora. Links criados dentro do seu servidor e sua URL personalizada passam normalmente. Qualquer link apontando pra outro lugar é barrado.

![Configuração do anti-invite no painel do Delfus](../assets/dashboard/anti-invite.webp){ .dx-shot width="1200" height="1227" fetchpriority=high }

*Configuração do anti-invite no [Dashboard](https://admin.delfus.app) (exemplo com dados de demonstração).*

## Como funciona

O bot monitora as mensagens dos membros (ignora as de outros bots). A cada envio, faz uma checagem rápida: tem link de convite? É do seu servidor ou de fora?

- Convite **do seu servidor**: passa (comportamento padrão).
- Convite **de fora**: a mensagem some e a punição configurada entra em ação.

Tudo em tempo real, no instante do envio. Sem fila nem espera.

Você não precisa dizer ao bot quais convites são seus. Ele monta a lista sozinho na inicialização e atualiza sempre que um convite é criado ou expira. Um link recém-feito por um membro legítimo já vale como interno na hora.

!!! example "Exemplo"
    Um usuário entra e posta no chat geral: "vem pro meu server, melhor que esse aqui: discord.gg/outroserver".

    O Delfus apaga a mensagem na hora, manda um aviso marcando o autor (que some em ~8 segundos pra não poluir o canal), registra no seu canal de logs e aplica a punição configurada, digamos 10 minutos de silêncio.

Na violação, o bot faz quatro coisas independentes. Se uma falhar, as outras seguem:

1. **Apaga a mensagem** com o convite.
2. **Avisa no canal** (opcional) marcando o autor. O aviso some sozinho em ~8 segundos.
3. **Registra** no canal de registro que você escolher, com embed detalhado: quem foi, em qual canal, a ação aplicada e os códigos detectados.
4. **Pune o membro** conforme você configurou: nada, advertência, silêncio temporário, expulsão ou banimento.

### Rajada de convites

O filtro vale também no meio de uma rajada: se alguém cola dezenas de convites seguidos, todos são apagados. Para não virar spam de moderação, depois da primeira violação o Delfus passa 10 segundos só apagando os convites seguintes da mesma pessoa. Resultado: uma punição, um aviso no canal e um registro, não um para cada mensagem.

## Comandos

Não há comando de barra. O Anti-invite roda 100% automático e todos os ajustes ficam no painel.

## Configuração

Configure pelo painel em [admin.delfus.app](https://admin.delfus.app), em **Proteções > Convites**. Ajuste e clique em **Salvar**.

- **Modo de Convites:** **Desligada** (convites de outros servidores ficam no chat) ou **Agindo** (apaga o convite de outro servidor na hora). Vem desligado.
- **Além de apagar:** o convite é sempre apagado; aqui você escolhe se quem mandou também leva uma punição: **Só apagar o convite (recomendado)**, **Apagar e dar um aviso (advertência)**, **Apagar e silenciar**, **Apagar e expulsar** ou **Apagar e banir**. No silêncio, escolha o tempo em **Silenciar por** (até 28 dias; sem definir, 10 minutos). O **Motivo** (até 500 caracteres) vai na mensagem privada para o membro e no registro.
- **Quem fica de fora:**
    - **Cargos liberados:** quem tem um desses cargos pode mandar convite. Bom para equipe e parceiros oficiais.
    - **Canais liberados:** canais onde convite pode. Útil para áreas de divulgação ou parcerias.
    - **Liberar convites deste servidor:** ligado por padrão, libera seus links e a URL personalizada. Desligado, até convite daqui é apagado.
- **Aviso no chat:** **Avisar quem mandou no canal** liga o recado público ao autor, que some em 8 segundos. Em **Recado** (até 2.000 caracteres) você troca o texto; em branco, usa o recado padrão. A marcação de quem mandou entra sozinha.
- **Registro:** o **Canal de registro**, onde cada convite apagado fica anotado. Em branco, não anota.

!!! note "Aplica na hora"
    Depois de salvar, a configuração vai pro bot automaticamente. Não precisa reiniciar nada.

!!! warning "Permissões"
    O bot precisa de **Gerenciar Mensagens** (apagar), **Gerenciar Servidor** (reconhecer os convites internos), **Enviar Mensagens** (avisos e logs) e a permissão da punição escolhida (**Moderar Membros**, **Expulsar** ou **Banir**).

    O cargo do bot precisa estar **acima** do cargo de quem ele vai punir. Senão o Discord recusa o mute/kick/ban.

## Exemplos

!!! example "Bloquear concorrentes, mas liberar seus próprios links"
    Escolha **Agindo**, mantenha **Liberar convites deste servidor** ligado e, em **Além de apagar**, escolha **Apagar e silenciar** por 10 minutos.

    Resultado: seus membros compartilham links do seu servidor à vontade, mas qualquer `discord.gg` de fora é apagado e o autor fica 10 minutos de castigo.

!!! example "Tolerância zero, exceto num canal"
    Escolha **Agindo**, **desligue** **Liberar convites deste servidor** e adicione o canal de parcerias aos **Canais liberados**.

    Agora nenhum convite passa em lugar nenhum, só naquele canal onde a equipe divulga.

!!! example "Moderação suave, só pra acompanhar"
    Deixe **Só apagar o convite (recomendado)**, mantenha **Avisar quem mandou no canal** ligado com um recado educado e escolha um **Canal de registro**.

    O bot apaga os convites externos, avisa o autor de forma amigável e guarda o histórico pra equipe, sem punir ninguém.

## Perguntas frequentes

### Os convites do meu próprio servidor são apagados?
Não, desde que **Liberar convites deste servidor** esteja ligado (o padrão). O bot reconhece seus links e sua URL personalizada como internos. Se desligar, tudo é removido, inclusive os seus.

### A equipe de moderação também é afetada?
Não, se você colocar os cargos da equipe nos **cargos liberados**. Quem tem um cargo liberado é ignorado pelo Anti-invite. O mesmo vale pra canais inteiros, via **canais liberados**.

### Por que o aviso no canal some sozinho?
É de propósito. O aviso marcando o autor some em ~8 segundos pra não acumular mensagens de moderação no chat. Pra registro permanente, use um **Canal de registro**.

### O bot pega convites com `https://`, `www` ou em maiúsculas?
Pega tudo. Reconhece `discord.gg`, `discord.com/invite` e `discordapp.com/invite`, com ou sem `https://` e `www.`, sem ligar pra maiúsculas ou minúsculas.

!!! tip "Dica"
    Combine as duas listas: **cargos liberados** pra equipe e parceiros oficiais, **canais liberados** pra áreas de divulgação. Você bloqueia convites externos no servidor inteiro sem atrapalhar quem precisa compartilhar links.

Veja também: [Anti-raid](anti-raid.md), [Filtros de mensagem](filtros-mensagem.md), [Honeypot](honeypot.md), [Encurtador de links](links.md).
