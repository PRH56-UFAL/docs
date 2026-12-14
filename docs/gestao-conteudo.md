---
layout: default
title: Gestão de conteúdo
permalink: /gestao-conteudo.html
---

# Fluxo de cadastro e atualização de conteúdo

Use o [painel administrativo do WordPress](https://ctec.ufal.br/grupo/prh56/wp-admin/) para cadastrar e atualizar o conteúdo do site. Consulte o [modelo de conteúdo]({{ '/modelo-de-conteudo.html' | relative_url }}) para ver os campos disponíveis em cada tipo de cadastro.

## Criando um novo conteúdo

```mermaid
flowchart LR
    A["Acessar o painel do WordPress com suas credenciais"] --> B["Selecionar o tipo de conteúdo no menu lateral"]
    B --> C["Clicar em Adicionar Novo"]
    C --> D["Preencher o título e os campos personalizados"]
    D --> E["Clicar em Publicar"]
```

#### Passos detalhados

1. Acesse o painel administrativo do WordPress com suas credenciais.
2. No menu lateral, selecione a entidade que deseja cadastrar (Edital, Movimentação, Membro, Evento, Notícia, Pesquisa ou Publicação).
3. Clique em "Adicionar Novo" para criar um novo conteúdo.
4. Preencha o título e os campos personalizados do conteúdo, conforme necessário.
5. Clique em "Publicar" para salvar o conteúdo no site.

A seguir, detalhamos algumas especificidades de entidades.

### Edital e movimentação

Siga os passos acima para cadastrar um novo edital. Para cadastrar uma movimentação, selecione o edital ao qual a movimentação pertence no campo de relacionamento.

Veja os campos de [Edital]({{ '/modelo-de-conteudo.html' | relative_url }}#edital) e [Movimentação]({{ '/modelo-de-conteudo.html' | relative_url }}#movimentacao).

```mermaid
flowchart LR
    A["Acessar o painel do WordPress com suas credenciais"] --> B["Selecionar o tipo de conteúdo no menu lateral"]
    B --> C["Clicar em Adicionar Novo"]
    C --> D["Preencher o título e os campos personalizados"]
    D --> E{"Qual é o tipo de conteúdo?"}
    E -->|Movimentação| F{"Edital já existe?"}
    F -->|Não| H["Cadastrar o edital primeiro"] --> B
    F -->|Sim| G["Selecionar o edital no campo de relacionamento"]
    E --> |Edital| J["Clicar em publicar"]
    G --> J
```

### Notícia

Para definir a imagem destacada da notícia, utilize o campo "Imagem destacada" no painel administrativo do WordPress. A imagem destacada será exibida na listagem de notícias e na página individual da notícia.

```mermaid
flowchart LR
    A["Acessar o painel do WordPress com suas credenciais"] --> B["Selecionar o tipo de conteúdo no menu lateral"]
    B --> C["Clicar em Adicionar Novo"]
    C --> D["Preencher o título e os campos personalizados"]
    D --> E["Definir a imagem destacada"]
    E --> F["Clicar em Publicar"]
```

### Membro

Deve ser inserida uma imagem de perfil no campo "Foto" na lateral direita do painel administrativo do WordPress. A imagem será exibida na listagem de membros.

Veja os [campos e as regras de classificação de membros]({{ '/modelo-de-conteudo.html' | relative_url }}#membro).

```mermaid
flowchart LR
    A["Acessar o painel do WordPress com suas credenciais"] --> B["Selecionar o tipo de conteúdo no menu lateral"]
    B --> C["Clicar em Adicionar Novo"]
    C --> D["Preencher o título e os campos personalizados"]
    D --> E["Definir a imagem de perfil"]
    E --> F["Clicar em Publicar"]
```

## Atualizando um conteúdo existente

```mermaid
flowchart LR
    A["Acessar o painel do WordPress com suas credenciais"] --> B["Selecionar o tipo de conteúdo no menu lateral"]
    B --> C["Clicar em Todos os [Entidade]"]
    C --> D["Clicar no título do conteúdo"]
    D --> E["Alterar os campos personalizados"]
    E --> F["Clicar em Atualizar"]
```

#### Passos detalhados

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

```mermaid
flowchart LR
    A["Acessar o painel do WordPress com suas credenciais"] --> B["Abrir Páginas no menu lateral"]
    B --> C["Escolher uma página existente"]
    C --> D["Clicar em Duplicar ou Clone"]
    D --> E["Editar o título e o conteúdo da cópia"]
    E --> F["Clicar em Publicar"]
```

#### Passos detalhados

1. Acesse o painel administrativo do WordPress com suas credenciais.
2. No menu lateral, selecione "Páginas" e escolha uma página existente para duplicar.
3. Clique em "Duplicar" (ou "Clone") para criar uma cópia da página selecionada.
4. Edite o título e o conteúdo da nova página conforme necessário.
5. Clique em "Publicar" para salvar a nova página no site.

### Método 2: Criando uma página do zero

```mermaid
flowchart LR
    A["Acessar o painel do WordPress com suas credenciais"] --> B["Abrir Páginas no menu lateral"]
    B --> C["Clicar em Adicionar Nova"]
    C --> D["Preencher o título e o conteúdo da nova página"]
    D --> E["Clicar em Publicar"]
```

#### Passos detalhados

1. Acesse o painel administrativo do WordPress com suas credenciais.
2. No menu lateral, selecione "Páginas" e clique em "Adicionar Nova".
3. Preencha o título e o conteúdo da nova página conforme necessário.
4. Clique em "Publicar" para salvar a nova página no site.

<script type="module">
  const blocks = document.querySelectorAll('pre > code.language-mermaid, .language-mermaid pre > code')
  if (blocks.length > 0) {
    import('https://cdn.jsdelivr.net/npm/mermaid@12.4.1/dist/mermaid.esm.min.mjs').then(
      async ({default: mermaid}) => {
        mermaid.initialize({
          startOnLoad: false,
          theme: 'redux-color',
          look: 'classic',
          layout: 'dagre',
        })
        blocks.forEach((code) => {
          const pre = document.createElement('pre')
          pre.className = 'mermaid'
          pre.textContent = code.textContent
          const block = code.closest('.highlighter-rouge') ?? code.parentElement
          block.replaceWith(pre)
        })
        await mermaid.run()
      },
    )
  }
</script>
