---
description: Como adicionar o bot Delfus ao seu servidor Discord — link de convite, permissões necessárias e o que acontece logo após a instalação.
---

# Adicionar o bot

Convide o Delfus para o seu servidor Discord e dê as permissões certas. Em poucos minutos ele já está rodando.

## 1. Convidar o Delfus

Abra o link de convite e escolha o servidor. Para o Delfus entrar com todas as permissões, convide como dono ou com **Administrador** nesse servidor: o Discord não deixa dar ao bot uma permissão que você não tem.

[Convidar o Delfus](https://discord.com/oauth2/authorize?client_id=1401773694711369801&scope=bot%20applications.commands&permissions=2543567645437686&response_type=code&redirect_uri=https%3A%2F%2Fadmin.delfus.app%2Fapi%2Finstall%2Fcallback&state=docs_guia){ .md-button .md-button--primary }

Depois de autorizar, você volta para o painel já no seu servidor, com os primeiros passos. Se o painel pedir, entre com o Discord antes.

!!! tip "Permissões"
    O convite pede só o que os recursos usam: criar o canal de registro, dar cargos, apagar golpe, abrir tickets, punir. **Administrador não está na lista.** Dá para desmarcar o que você não quiser na tela do Discord, e o painel avisa se um recurso ligado ficar sem a permissão dele. O anti-invite, por exemplo, precisa de **Gerenciar Servidor** para reconhecer os convites do próprio servidor: sem ela, trata todo convite como de fora.

    **Canais e categorias privados:** o Delfus só vê os que tiverem o cargo dele. Abra **Editar canal → Permissões**, adicione o cargo **Delfus** e libere **Ver canal** e **Enviar mensagens**.

    O cargo do Delfus precisa ficar **acima** dos cargos que ele dá e de quem ele pune: o Discord não deixa nenhum bot mexer em quem está acima dele.

!!! note "Já tinha o Delfus com Administrador?"
    Nada muda sozinho. Mas autorizar o bot de novo pelo link troca o Administrador pela lista de permissões, e ele deixa de ver os canais privados em que o cargo dele não está.

## 2. Mensagem de boas-vindas

Quando o Delfus entra, ele manda uma mensagem no servidor e uma DM para o dono, com um resumo dos próximos passos. Tudo já vem em **português** por padrão. Para mudar, veja [Idioma](idioma.md).

## Deu algo errado?

Os dois tropeços mais comuns na instalação:

- **"Você precisa de permissão" ao abrir o convite** — só quem tem **Gerenciar Servidor** no servidor de destino consegue adicionar bots. Se o servidor não aparece na lista do convite, é isso. E para o Delfus entrar com todas as permissões, quem convida precisa ter Administrador ou ser o dono.
- **O bot entrou mas não age (não dá cargo, não apaga mensagem)** — veja primeiro se o painel mostra o aviso de permissão no topo. Se mostra, clique em **Dar permissão**, como dono ou com Administrador. Se o problema é em um canal só, ele deve ser privado: adicione o cargo do Delfus nas permissões do canal. Com as permissões no lugar, é hierarquia: o Discord só deixa o bot mexer em cargos **abaixo** do cargo dele. Abra **Configurações do servidor → Cargos** e arraste o cargo do Delfus para cima dos cargos que ele vai gerenciar.

## 3. Próximos passos

<div class="grid cards" markdown>

-   :material-cog: **Configuração inicial**

    [:octicons-arrow-right-24: Configurar canais e módulos](configuracao.md)

-   :material-translate: **Idioma**

    [:octicons-arrow-right-24: Trocar o idioma do bot](idioma.md)

</div>

