---
description: "Sequência do Delfus para Discord: cargos para quem bate uma meta de mensagens por dia, vários dias seguidos. Premia a constância, com folga para um dia ruim e o comando /sequencia."
---

# Sequência

A Sequência dá cargos para quem volta todo dia. Você define uma meta de mensagens por dia. Cada dia em que o membro bate a meta soma 1 à sequência dele, e, ao chegar a um número de dias seguidos, ele ganha o cargo daquela faixa. Ex.: 7 dias dão "Ativo", 30 dias dão "Fiel".

Ela premia a constância, não quem manda muita mensagem num dia só. Quem para de bater a meta perde a sequência e o cargo dela, depois da folga que você escolher.

Fica no [Dashboard](https://admin.delfus.app), em **Engajamento > Sequência**, e no comando `/sequencia`.

## Como funciona

### A meta do dia

Em **Mensagens por dia**, escolha quantas mensagens contam como um dia ativo, de 1 a 1000. Comece baixo, entre 5 e 20.

- Mensagens de bots não contam, e o que a moderação automática apaga também não.
- Só mensagens contam. Tempo em canal de voz ainda não entra na meta.
- O dia vira à meia-noite pelo fuso do servidor, o mesmo das **Configurações do Bot**. A tela diz qual fuso está em uso (por exemplo, "Horário Padrão de Brasília").

### Onde as mensagens contam

Em **Onde as mensagens contam**, escolha uma aba:

- **Todos os canais:** toda mensagem conta, em qualquer canal.
- **Só estes:** contam só as mensagens nos canais que você escolher (até 25).
- **Todos menos estes:** contam todos os canais, menos os que você escolher (até 25). Bons candidatos para deixar de fora: canais de bot e de comandos.

Mensagens em tópicos contam à parte: escolher #geral não inclui os tópicos abertos nele.

### Folga

A **Folga** é quantos dias seguidos sem bater a meta não zeram a sequência:

- **Nenhuma: perdeu um dia, zera.**
- **1 dia** (o padrão).
- **2 dias.**

O dia de folga não soma, só não zera. Ex.: com folga de 1 dia, quem está com 10 dias e falha um dia continua com 10; se bater a meta no dia seguinte, vai para 11. Se falhar dois dias seguidos, a sequência zera.

### Faixas

Cada faixa é um número de **Dias seguidos** e um **Cargo**. Clique em **Adicionar faixa** para criar uma. São até 10 faixas, e cada número de dias e cada cargo só podem estar numa faixa.

**Manter as faixas anteriores** decide o que acontece quando a pessoa sobe de faixa:

- **Ligado:** quem chega a 30 dias fica com os cargos de 7 e de 30.
- **Desligado:** fica só com o cargo da maior faixa alcançada.

### Quando o cargo chega e quando sai

O Delfus confere as sequências logo depois da virada do dia, pelo fuso do servidor. É nessa hora que o dia de ontem soma e que o cargo de uma faixa nova chega. Bater a meta hoje não dá o cargo na hora: o dia conta quando virar.

Na prática, o cargo aparece na primeira hora depois da meia-noite. Em servidor muito grande, com milhares de pessoas mudando de faixa no mesmo dia, o Delfus troca os cargos aos poucos e isso pode levar algumas horas.

Quando a sequência quebra (passou da folga), o cargo sai, sem aviso por mensagem direta. Se a pessoa voltar a bater a meta, a sequência recomeça do 1 e os cargos voltam conforme ela alcança as faixas de novo.

### O comando /sequencia

O membro acompanha a própria sequência com `/sequencia`. Só quem usou vê a resposta. Ela mostra:

- a sequência atual e o recorde;
- o progresso de hoje ("Hoje: 3 de 10 mensagens"), com até um minuto de atraso;
- a folga usada, e o aviso quando ela acabou ("se não bater a meta hoje, a sequência zera");
- o próximo cargo e com quantos dias ele chega, ou que a pessoa já chegou à maior faixa;
- as regras do servidor: a meta, o fuso, os canais que contam e a folga.

Ninguém vê a sequência de outra pessoa. Não há ranking público.

### O cartão Hoje

Na tela, o cartão **Hoje** mostra quantos membros estão em cada faixa agora, contados na última virada do dia, pelo nome do cargo, e quantos estão em sequência antes da primeira faixa. É só a contagem: o painel não mostra quem é. Logo depois de ligar, o cartão diz que os números aparecem depois da primeira virada do dia.

## Comandos

| Comando | O que faz |
| --- | --- |
| `/sequencia` | Mostra a sua sequência, o recorde, o progresso de hoje, a folga e o próximo cargo. Só você vê. |

## Configuração

Abra o [Dashboard](https://admin.delfus.app) e vá em **Engajamento > Sequência**. A Sequência vem desligada.

1. Ligue **Ligar a Sequência**.
2. Em **Mensagens por dia**, escolha a meta.
3. Em **Onde as mensagens contam**, escolha a aba e, se for o caso, os canais.
4. Escolha a **Folga**.
5. Em **Faixas**, clique em **Adicionar faixa**, preencha **Dias seguidos** e escolha o **Cargo**. Repita para cada faixa.
6. Escolha se quer **Manter as faixas anteriores**.
7. Clique em **Salvar**.

Se algo estiver errado (faixa sem cargo, o mesmo cargo ou o mesmo número de dias em duas faixas, **Só estes** sem nenhum canal, meta em branco), a tela marca o campo e não salva.

Cargos de integração (de um bot ou app) não aparecem para escolher: o Discord não deixa o Delfus dar esses cargos. Cargo que você mesmo não pode dar aparece travado, com o motivo.

## Exemplos

!!! example "Comunidade de bate-papo"
    Meta de 10 mensagens por dia, **Todos menos estes** com #comandos e #bots, folga de 1 dia. Faixas: 3 dias → "Presente", 7 dias → "Ativo", 30 dias → "Fiel", com **Manter as faixas anteriores** desligado. Quem conversa todo dia vai trocando de cargo; quem some por mais de um dia volta ao começo.

!!! example "Só o canal do evento"
    Durante um desafio de uma semana, **Só estes** com #desafio, meta de 1 mensagem por dia e folga **Nenhuma**. Uma faixa: 7 dias → "Completou o desafio".

## Requisitos

- **Gerenciar cargos**, para dar e tirar os cargos das faixas.
- O cargo do Delfus **acima** dos cargos das faixas. A tela avisa quando um cargo escolhido está acima do cargo do Delfus. Arraste o cargo dele para cima em Configurações do servidor > Cargos.

## Privacidade

- O Delfus guarda, para cada membro, só a sequência atual, o recorde e as datas que precisa para contar os dias. Nunca o conteúdo das mensagens: a meta usa só a contagem.
- Quando o Delfus sai do servidor, esses dados são apagados.
- Quando a sequência de alguém zera e fica parada, o registro dela some em 30 dias.
- Não há ranking público. O membro vê a própria sequência; a administração vê só quantos membros há em cada faixa.

## Problemas comuns

### O cargo de uma faixa não foi dado
O cargo provavelmente está acima do cargo do Delfus. O Delfus não consegue dar nem tirar esse cargo e segue sem ele. Arraste o cargo do Delfus para cima dos cargos das faixas.

### O bot ficou fora do ar e alguém perdeu um dia
As mensagens do período em que o bot ficou fora do ar não são contadas, e isso pode custar um dia a quem estava no limite da meta. A folga de 1 dia cobre uma queda curta. Uma queda mais longa pode zerar sequências.

### Escolhi #geral em "Só estes", mas as mensagens de um tópico não contaram
Tópicos contam à parte do canal em que foram abertos. Se quiser que as mensagens em tópicos contem, use **Todos os canais** ou **Todos menos estes**.

### O /sequencia diz que a meta não foi definida
A Sequência está ligada sem **Mensagens por dia**. Preencha a meta no painel e salve.

!!! tip "Dica"
    Comece com uma meta baixa e duas ou três faixas (por exemplo, 3, 7 e 30 dias). Divulgue o `/sequencia` no servidor: é por ele que o membro sabe quanto falta para o próximo cargo.

Veja também: [Recompensas de boost](boost.md), [Cargos automáticos](auto-roles.md), [Análise e insights](analise.md).
