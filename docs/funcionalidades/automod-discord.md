---
description: "AutoMod do Discord com o Delfus: cria as regras de marcações em massa, spam, lista pronta e palavras proibidas no Discord, registra cada bloqueio e pune quem insiste."
---

# AutoMod do Discord

O Discord tem um filtro próprio, o AutoMod, que barra a mensagem **antes** de ela aparecer no canal e continua barrando mesmo com o Delfus fora do ar. O que ele não faz sozinho é punir mais forte quem insiste. Nesta aba, o Delfus cria as regras do AutoMod por você, registra cada bloqueio no canal da equipe e aplica uma punição a cada vez que a mesma pessoa é barrada.

Fica no [Dashboard](https://admin.delfus.app), em **Proteções > AutoMod do Discord**.

## Como funciona

São duas partes que trabalham juntas: as **regras**, que o Discord aplica, e o **registro e a punição**, que ficam com o Delfus.

### Regras no Discord

Ligar uma regra aqui cria a regra em Configurações do servidor > AutoMod, e ela vale na hora. Desligar apaga a regra feita pelo Delfus. O interruptor grava sozinho, sem precisar de **Salvar alterações**.

| Regra | O que barra |
| --- | --- |
| **Marcações em massa** | A mensagem que marca gente demais de uma vez. Também liga a proteção do Discord contra ataques de marcação. Você escolhe o limite em **Marcações por mensagem** e clica em **Aplicar o limite**. |
| **Spam** | Mensagens com cara de propaganda e golpe, pelo detector do próprio Discord. |
| **Lista pronta do Discord** | Palavrões, conteúdo sexual e ofensas, pelas listas que o próprio Discord mantém. Ninguém precisa escrever palavras. |
| **Palavras proibidas** | A sua lista do filtro **Palavras proibidas**, em [Mensagens](filtros-mensagem.md). |

O botão **Ligar as recomendadas** liga de uma vez **Marcações em massa**, **Spam** e **Lista pronta do Discord**, que não dependem de lista sua.

O Discord aceita uma regra de cada tipo por servidor nas três primeiras. Se outra pessoa ou outro bot já criou uma do mesmo tipo, a linha aparece com o selo **Criada por outra pessoa** e sem interruptor: ela só muda pelo Discord.

!!! note "Palavras proibidas no Discord"
    A regra leva a lista salva em **Mensagens**. Ao salvar a lista lá, a regra daqui recebe a nova. Se as duas ficarem diferentes, a linha mostra quantas palavras tem cada uma e o botão **Atualizar agora**. A lista vazia aparece com o link **Escrever a lista**. O AutoMod do Discord aceita até 1.000 palavras, de até 60 caracteres cada, e no máximo 6 regras de palavras por servidor.

!!! note "O AutoMod do Discord compara a palavra como foi escrita"
    Disfarces como `1d10t4` ou letras separadas passam pela regra do Discord. Quem pega esses disfarces é o filtro **Palavras proibidas** do Delfus, em [Mensagens](filtros-mensagem.md). Usar os dois juntos cobre os dois casos.

Os cargos e canais de **Quem fica de fora de todos os filtros**, em Mensagens, ficam de fora destas regras também (até 20 cargos e 50 canais). Ao salvar Mensagens, as regras do Delfus recebem o canal de registro e as exceções novas, e a de palavras, a lista.

### Outras regras do servidor

As regras feitas por outra pessoa ou bot aparecem em **Outras regras do servidor**, com o tipo, o número de palavras e se estão ligadas. O Delfus conta e pune os bloqueios delas também, mas elas só mudam pelo Discord, em Configurações do servidor > AutoMod.

### Registro e punição

Cada vez que o AutoMod do Discord barra uma mensagem, o Delfus anota no canal de registro de [Mensagens](filtros-mensagem.md), sem o texto da mensagem. Em **Punições para quem repete**, você monta até quatro linhas do tipo "a partir da vez X, faça Y", como nos filtros: **Avisar (advertência)**, **Castigo**, **Expulsar**, **Banir** ou **Só alertar a equipe**.

- Só conta regra que barra a mensagem: regra que só alerta não conta.
- Bloqueios com menos de 10 segundos de diferença contam uma vez só.
- A contagem zera com o tempo de **Esquecer as vezes depois de**, em Mensagens.
- Quem fica de fora dos filtros não é punido.

Sem nenhuma punição marcada, o Delfus só registra.

### Os modos

No topo da tela, **Modo de AutoMod do Discord** tem três opções. Em todas, o Discord continua barrando as mensagens pelas regras ligadas; o modo muda só o que o Delfus faz:

- **Desligada:** o Delfus para de contar.
- **Observando:** registra cada bloqueio no canal de registro e diz o que faria. Não pune.
- **Agindo:** registra cada bloqueio e pune quem repete, com as punições marcadas. Antes, o Delfus mostra o que vai aplicar e pede confirmação (**Passar a agir?**).

Escolha o modo e clique em **Salvar alterações**. **Observando** e **Agindo** ficam travados sem a permissão **Gerenciar Servidor** (veja [Requisitos](#requisitos)). Com a tela **Mensagens** desligada, o Delfus não conta nem pune nada daqui, e a tela avisa.

### Observando por padrão

Num servidor que nunca salvou esta parte, o Delfus já conta, em silêncio, quem o AutoMod do Discord barrou e quantas vezes. Não registra no canal, não pune e não avisa ninguém. O cartão **Observando por padrão** mostra **O que ele teria feito nos últimos 7 dias** e, em **Quando quiser mudar**, três caminhos:

- **Receber os avisos:** escolha um canal, de preferência privado da equipe, e clique em **Salvar e receber os avisos**. Esse canal vira o canal de registro de Mensagens, e o Delfus passa a registrar ali cada bloqueio, ainda sem punir.
- **Passar a agir:** o Delfus passa a registrar cada bloqueio e a punir quem repete, com as punições marcadas abaixo. Sem nenhuma punição marcada, ele só registra.
- **Desligar a observação:** o Delfus para de contar. O Discord continua barrando.

Para desfazer o que salvou aqui, use **Voltar ao padrão**, no fim da tela: o Delfus volta a só contar, sem avisar ninguém. As regras que já estão no Discord continuam lá.

### O que o Delfus não faz

- Não edita nem apaga regras do AutoMod criadas por outra pessoa ou outro bot.
- Não guarda nem posta o texto das mensagens barradas.
- Não pega disfarces de palavras: isso é com o filtro **Palavras proibidas** de Mensagens.

## Comandos

Esta aba não tem comando de barra. As regras ficam no Discord, e o resto é configurado no painel.

## Configuração

Abra o [Dashboard](https://admin.delfus.app) e vá em **Proteções > AutoMod do Discord**. A tela tem estas partes:

1. **Modo de AutoMod do Discord:** **Desligada**, **Observando** ou **Agindo**.
2. **Regras no Discord:** os interruptores das quatro regras e o botão **Ligar as recomendadas**. Se a tela tiver alteração não salva, os interruptores ficam travados: salve ou descarte antes, porque as regras usam o que está salvo.
3. **Outras regras do servidor**, se houver.
4. **Punições para quem repete.**

O canal de registro e as exceções ficam na tela [Mensagens](filtros-mensagem.md), em **Avisos e registro** e **Quem fica de fora de todos os filtros**.

## Exemplos

!!! example "Começar pelo básico"
    Clique em **Ligar as recomendadas**. O Discord passa a barrar marcações em massa, spam e as palavras da lista pronta na hora, mesmo com o Delfus fora do ar. O Delfus segue contando em silêncio quem foi barrado.

!!! example "Punir quem insiste"
    Em **Punições para quem repete**, marque advertência a partir da 1ª vez e castigo de 10 minutos a partir da 3ª. Escolha **Agindo**, confirme e salve. Quem for barrado várias vezes seguidas passa a levar castigo, sem ninguém da equipe clicar em nada.

!!! example "Palavras proibidas antes de aparecerem"
    Em **Mensagens**, ligue **Palavras proibidas**, escreva a lista e salve. Aqui, ligue a regra **Palavras proibidas**. Agora o Discord barra a palavra antes de ela aparecer, e o filtro do Delfus pega os disfarces que o Discord deixa passar.

## Requisitos

- **Gerenciar Servidor:** sem ela, o Discord não avisa o Delfus do que barrou e as regras não podem ser ligadas daqui. A tela mostra **Falta permissão**, explica como dar e traz o botão **Verificar de novo**.
- **Enviar Mensagens** no canal de registro.
- A permissão de cada punição que você usar: **Moderar Membros** (castigo), **Expulsar Membros** e **Banir Membros**.
- O cargo do Delfus acima do cargo de quem ele vai punir.

## Perguntas frequentes

### O AutoMod do Discord barra mesmo com o Delfus fora do ar?
Barra. As regras ficam no próprio Discord. Fora do ar, o Delfus só não registra nem pune.

### Qual a diferença para os filtros de Mensagens?
A regra do Discord barra a mensagem antes de ela aparecer, mas compara a palavra como foi escrita. O filtro do Delfus apaga depois que a mensagem aparece, pega disfarces e tem mais tipos de abuso (flood, textão, links...). Juntos, um cobre o que o outro não faz.

### Posso mudar pelo painel uma regra que criei no Discord?
Não. O painel só liga, atualiza e apaga as regras que o Delfus criou. As suas aparecem em **Outras regras do servidor** e mudam pelo Discord. O Delfus conta e pune os bloqueios delas do mesmo jeito.

### Os filtros de texto estão esperando a liberação do Discord. Esta aba funciona?
Funciona. O AutoMod do Discord não depende de o Delfus ler o texto das mensagens.

Veja também: [Filtros de mensagem](filtros-mensagem.md), [Anti-invite](anti-invite.md), [Moderação e punições](moderacao.md).
