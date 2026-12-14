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

## Diagrama entidade-relacionamento

O diagrama representa os tipos de conteúdo do WordPress e seus vínculos no ACF. No modelo conceitual, cada movimentação pertence a um edital, cada pesquisa pode ter um bolsista e um orientador, e publicações podem ter vários membros como autores.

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
