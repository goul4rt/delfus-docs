---
description: Como adicionar o bot Delfus ao seu servidor Discord — link de convite, permissões necessárias e o que acontece logo após a instalação.
---

# Adicionar o bot

Convide o Delfus para o seu servidor Discord e dê as permissões certas. Em poucos minutos ele já está rodando.

## 1. Convidar o Delfus

Abra o link de convite e escolha o servidor. Você precisa ter a permissão **Gerenciar Servidor** nesse servidor.

[Convidar o Delfus](https://discord.com/oauth2/authorize?client_id=1401773694711369801&scope=bot%20applications.commands&permissions=8&response_type=code&redirect_uri=https%3A%2F%2Fadmin.delfus.app%2Fapi%2Finstall%2Fcallback&state=docs_guia){ .md-button .md-button--primary }

Depois de autorizar, você volta para o painel, já no seu servidor, com os primeiros passos.

!!! tip "Permissões"
    O convite pede **Administrador**. É o que deixa o Delfus criar o canal de registro, dar cargos, apagar golpe e aplicar punições sem você ajustar permissão por permissão.

    Prefere controlar? Depois de instalar, tire o Administrador em **Configurações do servidor → Cargos → Delfus** e dê só o que cada módulo usa: punições usam **Banir**, **Expulsar** e **Castigar Membros**, cargos usam **Gerenciar Cargos**, apagar mensagens usa **Gerenciar Mensagens**, e registro, tickets e voz usam **Gerenciar Canais**. Sem a permissão, o módulo não funciona.

    Com ou sem Administrador, o cargo do Delfus precisa ficar **acima** dos cargos que ele dá e de quem ele pune: o Discord não deixa nenhum bot mexer em quem está acima dele.

## 2. Mensagem de boas-vindas

Quando o Delfus entra, ele manda uma mensagem no servidor e uma DM para o dono, com um resumo dos próximos passos. Tudo já vem em **português** por padrão. Para mudar, veja [Idioma](idioma.md).

## Deu algo errado?

Os dois tropeços mais comuns na instalação:

- **"Você precisa de permissão" ao abrir o convite** — só quem tem **Gerenciar Servidor** no servidor de destino consegue adicionar bots. Se o servidor não aparece na lista do convite, é isso.
- **O bot entrou mas não age (não dá cargo, não apaga mensagem)** — quase sempre é hierarquia: o Discord só deixa o bot mexer em cargos **abaixo** do cargo dele. Abra **Configurações do servidor → Cargos** e arraste o cargo do Delfus para cima dos cargos que ele vai gerenciar. Se você tirou o Administrador, confira também se o cargo do Delfus tem a permissão que o módulo usa.

## 3. Próximos passos

<div class="grid cards" markdown>

-   :material-cog: **Configuração inicial**

    [:octicons-arrow-right-24: Configurar canais e módulos](configuracao.md)

-   :material-translate: **Idioma**

    [:octicons-arrow-right-24: Trocar o idioma do bot](idioma.md)

</div>

