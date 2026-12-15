---
description: Como adicionar o bot Delfus ao seu servidor Discord — link de convite, permissões necessárias e o que acontece logo após a instalação.
---

# Adicionar o bot

Convide o Delfus para o seu servidor Discord e dê as permissões certas. Em poucos minutos ele já está rodando.

## 1. Convidar o Delfus

Abra o link de convite e escolha o servidor. Para o Delfus entrar com todas as permissões, convide como dono ou com **Administrador** nesse servidor: o Discord não deixa dar ao bot uma permissão que você não tem.

[Convidar o Delfus](https://discord.com/oauth2/authorize?client_id=1401773694711369801&scope=bot%20applications.commands&permissions=8&response_type=code&redirect_uri=https%3A%2F%2Fadmin.delfus.app%2Fapi%2Finstall%2Fcallback&state=docs_guia){ .md-button .md-button--primary }

Depois de autorizar, você volta para o painel já no seu servidor, com os primeiros passos. Se o painel pedir, entre com o Discord antes.

!!! tip "Permissões"
    O convite pede **Administrador**. É o que deixa o Delfus criar o canal de registro, dar cargos, apagar golpe e aplicar punições sem você ajustar permissão por permissão.

    Dá para tirar o Administrador depois, em **Configurações do servidor → Cargos → Delfus**, mas sem ele o painel passa a avisar que falta permissão, o `/vip-admin` para de funcionar e cada módulo depende de o cargo do Delfus ter a permissão que ele usa, inclusive nas categorias privadas. O anti-invite, por exemplo, precisa de **Gerenciar Servidor** para reconhecer os convites do próprio servidor: sem ela, trata todo convite como de fora.

    Com ou sem Administrador, o cargo do Delfus precisa ficar **acima** dos cargos que ele dá e de quem ele pune: o Discord não deixa nenhum bot mexer em quem está acima dele.

## 2. Mensagem de boas-vindas

Quando o Delfus entra, ele manda uma mensagem no servidor e uma DM para o dono, com um resumo dos próximos passos. Tudo já vem em **português** por padrão. Para mudar, veja [Idioma](idioma.md).

## Deu algo errado?

Os dois tropeços mais comuns na instalação:

- **"Você precisa de permissão" ao abrir o convite** — só quem tem **Gerenciar Servidor** no servidor de destino consegue adicionar bots. Se o servidor não aparece na lista do convite, é isso. E para o Delfus entrar com **Administrador**, quem convida precisa ter Administrador ou ser o dono.
- **O bot entrou mas não age (não dá cargo, não apaga mensagem)** — veja primeiro se ele tem Administrador. Se o painel mostra o aviso de permissão no topo, está sem: o convite foi por um link antigo ou por alguém sem Administrador, ou o Administrador foi desmarcado ou tirado. Clique em **Reconvidar com permissões** no aviso, como dono ou com Administrador. Com o Administrador no lugar, é hierarquia: o Discord só deixa o bot mexer em cargos **abaixo** do cargo dele. Abra **Configurações do servidor → Cargos** e arraste o cargo do Delfus para cima dos cargos que ele vai gerenciar.

## 3. Próximos passos

<div class="grid cards" markdown>

-   :material-cog: **Configuração inicial**

    [:octicons-arrow-right-24: Configurar canais e módulos](configuracao.md)

-   :material-translate: **Idioma**

    [:octicons-arrow-right-24: Trocar o idioma do bot](idioma.md)

</div>

