---
layout: default
title: Gestão de conteúdo
permalink: /gestao-conteudo.html
---

# Fluxo de cadastro e atualização de conteúdo

Use o [painel administrativo do WordPress](https://ctec.ufal.br/grupo/prh56/wp-admin/) para cadastrar e atualizar o conteúdo do site. Consulte o [modelo de conteúdo]({{ '/modelo-de-conteudo.html' | relative_url }}) para ver os campos disponíveis em cada tipo de cadastro.

## Criando um novo conteúdo

1. Acesse o painel administrativo do WordPress com suas credenciais.
2. No menu lateral, selecione a entidade que deseja cadastrar (Edital, Movimentação, Membro, Evento, Notícia, Pesquisa ou Publicação).
3. Clique em "Adicionar Novo" para criar um novo conteúdo.
4. Preencha o título e os campos personalizados do conteúdo, conforme necessário.
5. Clique em "Publicar" para salvar o conteúdo no site.

A seguir, detalhamos algumas especificidades de entidades.

### Edital e movimentação

Siga os passos acima para cadastrar um novo edital. Para cadastrar uma movimentação, selecione o edital ao qual a movimentação pertence no campo de relacionamento.

Veja os campos de [Edital]({{ '/modelo-de-conteudo.html' | relative_url }}#edital) e [Movimentação]({{ '/modelo-de-conteudo.html' | relative_url }}#movimentacao).

### Notícia

Para definir a imagem destacada da notícia, utilize o campo "Imagem destacada" no painel administrativo do WordPress. A imagem destacada será exibida na listagem de notícias e na página individual da notícia.

### Membro

Deve ser inserida uma imagem de perfil no campo "Foto" na lateral direita do painel administrativo do WordPress. A imagem será exibida na listagem de membros.

Veja os [campos e as regras de classificação de membros]({{ '/modelo-de-conteudo.html' | relative_url }}#membro).

## Atualizando um conteúdo existente

1. Acesse o painel administrativo do WordPress com suas credenciais.
2. No menu lateral, selecione a entidade que deseja atualizar (Edital, Movimentação, Membro, Evento, Notícia, Pesquisa ou Publicação).
3. Clique em "Todos os [Entidade]" para visualizar a lista de conteúdos existentes.
4. Clique no título do conteúdo que deseja atualizar.
5. Faça as alterações necessárias nos campos personalizados do conteúdo.
6. Clique em "Atualizar" para salvar as alterações no site.

## Criando uma nova página

### Método 1: Duplicando uma página existente
{: #duplicar-pagina}

Este método é preferível para manter a consistência do layout e da estrutura do site, especialmente para páginas que compartilham o mesmo modelo de conteúdo.

1. Acesse o painel administrativo do WordPress com suas credenciais.
2. No menu lateral, selecione "Páginas" e escolha uma página existente para duplicar.
3. Clique em "Duplicar" (ou "Clone") para criar uma cópia da página selecionada.
4. Edite o título e o conteúdo da nova página conforme necessário.
5. Clique em "Publicar" para salvar a nova página no site.

### Método 2: Criando uma página do zero

1. Acesse o painel administrativo do WordPress com suas credenciais.
2. No menu lateral, selecione "Páginas" e clique em "Adicionar Nova".
3. Preencha o título e o conteúdo da nova página conforme necessário.
4. Clique em "Publicar" para salvar a nova página no site.

Para exibir uma listagem de entidades em uma nova página, consulte o [procedimento de criação de listagens com shortcode]({{ '/arquitetura.html' | relative_url }}#listagem-com-shortcode).
