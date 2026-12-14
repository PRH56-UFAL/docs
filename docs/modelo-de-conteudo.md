---
layout: default
title: Modelo de conteúdo
permalink: /modelo-de-conteudo.html
---

## Diagrama entidade-relacionamento

O diagrama representa os tipos de conteúdo do WordPress e seus vínculos no ACF.

```mermaid
erDiagram
    direction TB
    accTitle: Modelo de conteúdo do PRH-ANP 56/UFAL
    accDescr: Movimentações se vinculam a editais. Pesquisas se vinculam a membros como bolsistas ou orientadores, e publicações se vinculam a membros como autores.

    EDITAL ||..o{ MOVIMENTACAO : "reúne"
    PESQUISA }o..o| MEMBRO : "tem como bolsista"
    PESQUISA }o..o| MEMBRO : "tem como orientador"
    PUBLICACAO }o..o{ MEMBRO : "tem como autor"

    EDITAL["Edital"] {
        Texto titulo
        Texto subtitulo
        Seletor status
    }

    MOVIMENTACAO["Movimentação"] {
        Texto titulo
        Arquivo arquivo
    }

    MEMBRO["Membro"] {
        Texto nome
        Seletor cargo
        Texto curso
        Seletor area
        Texto laboratorio
        URL linkedin
        URL lattes
        Texto ano
    }

    EVENTO["Evento"] {
        Texto titulo
        Texto descricao
        Texto local
        Data inicio_evento
        Data fim_evento
    }

    NOTICIA["Notícia"] {
        WYSIWYG conteudo
        Data data
    }

    PESQUISA["Pesquisa"] {
        Texto numero_anp
        Texto ciclo
        Seletor area
        Texto laboratorio
    }

    PUBLICACAO["Publicação"] {
        Texto titulo
        Texto conferencfia
        Seletor areas
        URL link
    }
```

# Modelo de conteúdo

Os campos que possuem "(WP)" no nome são campos padrão do WordPress, como título e data. Os demais campos são personalizados, criados com o plugin Advanced Custom Fields (ACF). Abaixo estão listadas as entidades personalizadas e seus respectivos campos.

Para cadastrar ou editar esses conteúdos, consulte o [guia de gestão de conteúdo]({{ '/gestao-conteudo.html' | relative_url }}).

## Edital

{: #edital}

| Campo       | Tipo    | Descrição                                             |
| ----------- | ------- | ----------------------------------------------------- |
| titulo (WP) | Texto   | Título do edital                                      |
| subtitulo   | Texto   | Subtítulo do edital                                   |
| status      | Seletor | Status do edital (Em andamento, Cancelado, Encerrado) |

## Movimentação

{: #movimentacao}

| Campo       | Tipo                                 | Descrição                              |
| ----------- | ------------------------------------ | -------------------------------------- |
| titulo (WP) | Texto                                | Título da movimentação                 |
| arquivo     | Arquivo                              | Arquivo da movimentação                |
| edital      | Relacionamento com [Edital](#edital) | Edital ao qual a movimentação pertence |

## Membro (Equipe)

{: #membro}

O campo ACF **cargo** determina automaticamente a classificação do membro: `Discente` recebe o termo **Discente** e qualquer outro cargo válido recebe **Possível orientador**. Nos campos de pesquisa, o seletor de bolsista apresenta discentes e o de orientador apresenta possíveis orientadores. Relações já salvas são preservadas.

Para classificar membros cadastrados antes da instalação, acesse **Ferramentas → Classificação de membros** e selecione **Sincronizar membros**. A operação pode ser repetida e informa quais cadastros precisam de revisão por terem cargo vazio ou inválido. A classificação é mantida pelo arquivo `wp-content/mu-plugins/prh56-member-classification.php` e independe do tema ativo.

| Campo            | Tipo    | Descrição                                                              |
| ---------------- | ------- | ---------------------------------------------------------------------- |
| nome (Título WP) | Texto   | Nome do membro                                                         |
| cargo            | Seletor | Cargo do membro (Discente, Docente, Visitante, Gestão, Administrativo) |
| curso            | Texto   | Curso do membro                                                        |
| area             | Seletor | Área ou linha de pesquisa do membro da equipe                          |
| laboratorio      | Texto   | Laboratório do membro da equipe                                        |
| linkedin         | URL     | Link para o perfil do LinkedIn do membro                               |
| lattes           | URL     | Link para o currículo Lattes do membro                                 |
| ano              | Texto   | Ano de ingresso do membro na equipe (`yyyy`)                           |

## Evento

| Campo         | Tipo  | Descrição                |
| ------------- | ----- | ------------------------ |
| titulo (WP)   | Texto | Título do evento         |
| descricao     | Texto | Descrição do evento      |
| local         | Texto | Local do evento          |
| inicio_evento | Data  | Data do início do evento |
| fim_evento    | Data  | Data do fim do evento    |

## Notícia

| Campo     | Tipo    | Descrição           |
| --------- | ------- | ------------------- |
| conteudo  | WYSIWYG | Conteúdo da notícia |
| data (WP) | Data    | Data da notícia     |

## Pesquisa

| Campo       | Tipo                                 | Descrição                                      |
| ----------- | ------------------------------------ | ---------------------------------------------- |
| numero_anp  | Texto                                | Número do plano de trabalho                    |
| bolsista    | Relacionamento com [Membro](#membro) | Bolsista responsável pelo plano de trabalho    |
| orientador  | Relacionamento com [Membro](#membro) | Orientador responsável pelo plano de trabalho  |
| ciclo       | Texto                                | Ciclo do plano de trabalho (`mm/yyyy`)         |
| area        | Seletor                              | Área ou linha de pesquisa do plano de trabalho |
| laboratorio | Texto                                | Laboratório responsável pelo plano de trabalho |

## Publicação

| Campo        | Tipo                                 | Descrição                              |
| ------------ | ------------------------------------ | -------------------------------------- |
| titulo (WP)  | Texto                                | Título da publicação                   |
| conferencfia | Texto                                | Conferência ou periódico da publicação |
| areas        | Seletor                              | Área da publicação                     |
| autores_prh  | Relacionamento com [Membro](#membro) | Autores do PRH-56 da publicação        |
| link         | URL                                  | Link para a publicação                 |

<script type="module">
  const blocks = document.querySelectorAll('pre > code.language-mermaid, .language-mermaid pre > code')
  if (blocks.length > 0) {
    import('https://cdn.jsdelivr.net/npm/mermaid@12.4.1/dist/mermaid.esm.min.mjs').then(
      async ({default: mermaid}) => {
        mermaid.initialize({
          startOnLoad: true,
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
