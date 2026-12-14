---
layout: default
title: Início
permalink: /
---

# Documentação do Projeto PRH-ANP 56/UFAL

Este documento descreve a aplicação desenvolvida para o projeto PRH-ANP 56/UFAL com o objetivo de divulgar informações institucionais e acadêmicas. [Acesse o site institucional](https://ctec.ufal.br/grupo/prh56/).

O PRH-ANP tem como objetivo a formação/qualificação de talentos em temas de interesse do setor de Petróleo, Gás e Energia. O PRH se caracteriza por conceder bolsas de estudos aos alunos de Graduação, Mestrado, Doutorado e Pós-Doutorado, além de valor adicional a título de Taxa de Bancada. No ramo da Universidade Federal de Alagoas, o PRH-56 é credenciado para o tema de Tecnologias Digitais no setor de petróleo, gás e energia; financiado com recursos da Cláusula de Pesquisa, Desenvolvimento e Inovação (PD&I), prevista nos contratos de exploração e produção de petróleo e gás natural.

## Gerenciar conteúdo

[Gestão de conteúdo]({{ '/gestao-conteudo.html' | relative_url }}) orienta a equipe administrativa a cadastrar e atualizar conteúdo e criar páginas no WordPress.

## Entender a aplicação

- [Arquitetura]({{ '/arquitetura.html' | relative_url }}) descreve a estrutura do site, as tecnologias e as personalizações do WordPress.
- [Modelo de conteúdo]({{ '/modelo-de-conteudo.html' | relative_url }}) reúne os tipos de conteúdo, seus campos e relacionamentos.

## Diagrama de classes

Cada classe representa um tipo de conteúdo do WordPress. As setas mostram os relacionamentos cadastrados no ACF.

```mermaid
classDiagram
    direction TB
    accTitle: Modelo de conteúdo do PRH-ANP 56/UFAL
    accDescr: Movimentações se vinculam a editais. Pesquisas se vinculam a membros como bolsistas ou orientadores, e publicações se vinculam a membros como autores.

    class Edital {
        Texto titulo
        Texto subtitulo
        Seletor status
    }

    class Movimentacao["Movimentação"] {
        Texto titulo
        Arquivo arquivo
    }

    class Membro {
        Texto nome
        Seletor cargo
        Texto curso
        Seletor area
        Texto laboratorio
        URL linkedin
        URL lattes
        Texto ano
    }

    class Evento {
        Texto titulo
        Texto descricao
        Texto local
        Data inicio_evento
        Data fim_evento
    }

    class Noticia["Notícia"] {
        WYSIWYG conteudo
        Data data
    }

    class Pesquisa {
        Texto numero_anp
        Texto ciclo
        Seletor area
        Texto laboratorio
    }

    class Publicacao["Publicação"] {
        Texto titulo
        Texto conferencfia
        Seletor areas
        URL link
    }

    Movimentacao --> Edital : edital
    Pesquisa --> Membro : bolsista
    Pesquisa --> Membro : orientador
    Publicacao --> Membro : autores_prh
```

<script type="module">
  const blocks = document.querySelectorAll('pre > code.language-mermaid, .language-mermaid pre > code')
  if (blocks.length > 0) {
    import('https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs').then(
      async ({default: mermaid}) => {
        mermaid.initialize({startOnLoad: false, theme: 'default'})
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
