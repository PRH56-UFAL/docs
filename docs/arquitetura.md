---
layout: default
title: Arquitetura
permalink: /arquitetura.html
---

# Arquitetura

O projeto foi desenvolvido utilizando o WordPress, a fim de aproveitar a familiaridade de membros da equipe de apoio administrativo com a plataforma. Assim, mesmo que a equipe responsável pelo desenvolvimento do site não esteja mais disponível, a equipe de apoio administrativo poderá realizar atualizações e manutenções no site sem dificuldades. No mais, a natureza do WordPress permite que o site seja escalável, caso haja necessidade de expansão futura.

Dentro do WordPress, a linguagem de programação é PHP, com o uso de HTML, CSS e JavaScript para a construção do front-end. O banco de dados utilizado é o MySQL. Para mais informações sobre a arquitetura do WordPress, consulte a documentação oficial em https://wordpress.org/support/article/architecture/.

## Tecnologias

- ![WordPress](https://img.shields.io/badge/WordPress-%23117AC9.svg?style=for-the-badge&logo=WordPress&logoColor=white)
- ![PHP](https://img.shields.io/badge/php-%23777BB4.svg?style=for-the-badge&logo=php&logoColor=white)
- ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
- ![CSS](https://img.shields.io/badge/css-%23663399.svg?style=for-the-badge&logo=css&logoColor=white)
- ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
- ![MySQL](https://img.shields.io/badge/mysql-%234479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)

## Plugins

- Advanced Custom Fields (ACF)
- The Icon Block

## Configurações do WordPress

Como base, utilizamos o tema Twenty Twenty-Five, que é o tema padrão do WordPress. A escolha do tema foi feita com base na simplicidade e na facilidade de manutenção, além de ser um tema responsivo, garantindo uma boa experiência de navegação em dispositivos móveis. Para facilitar a gestão de entidades e conteúdos, utilizamos o plugin Advanced Custom Fields (ACF), que permite a criação de campos personalizados para os tipos de postagens. Para ícones, utilizamos o plugin The Icon Block, que permite a inserção de ícones em blocos de conteúdo. Todos os ícones utilizados no site foram obtidos da biblioteca Lucide Icons, disponível em https://lucide.dev/.

As páginas de conteúdos utilizam shortcodes para exibir listas de entidades, como membros da equipe, projetos e publicações. Para isso, utilizamos código personalizado em PHP, que é adicionado ao arquivo functions.php do tema. O código PHP é responsável por buscar os dados no banco de dados e exibi-los na página de forma organizada e estilizada.

O menu do painel é organizado pelo arquivo `wp-content/mu-plugins/prh56-admin-menu.php`: os links de conteúdo seguem a ordem do site, os demais ficam em Administração, e Posts e Comentários são ocultados da barra lateral. Para alterar a ordem, ajuste as listas de slugs nesse arquivo. A organização não altera permissões nem remove conteúdo.

## Estrutura do site

O site é estruturado em páginas principais, que são acessíveis através do menu de navegação. As páginas principais incluem:

- **Início**: Página inicial do site, com informações gerais sobre o PRH-56 e links para as demais páginas;
- **Editais**: Listagem dos editais do PRH-56 e seus anexos;
- **Equipe**: Listagem dos membros da equipe;
- **Eventos**: Listagem dos eventos realizados e participados pelo PRH-56;
- **Notícias**: Listagem das notícias relacionadas ao projeto;
- **Pesquisas**: Listagem dos planos de trabalho atualmente e historicamente desenvolvidos no âmbito do PRH-56;
- **Publicações**: Listagem das publicações afiliadas ao PRH-56, incluindo artigos, livros e trabalhos acadêmicos;
- **Sobre**: História e contexto geral do PRH-56;

Consulte o [modelo de conteúdo]({{ '/modelo-de-conteudo.html' | relative_url }}) para ver os campos e relacionamentos das entidades exibidas nessas páginas.

## Criar uma página de listagem com shortcode

{: #listagem-com-shortcode}

Uma nova listagem requer acesso ao repositório de código da aplicação e conhecimento de PHP e WordPress. O shortcode consulta os dados da entidade e renderiza a listagem.

1. Prepare uma cópia local do repositório de código da aplicação.
2. Implemente o shortcode, por exemplo `[lista_entidades]`, no código do tema e carregue a implementação pelo arquivo `functions.php` do tema ativo.
3. Crie uma página no ambiente de teste, insira o shortcode e confira se a listagem é exibida corretamente.
4. Sincronize as alterações com o repositório remoto da aplicação e confirme que o shortcode está disponível em produção.
5. Em produção, [duplique uma página existente]({{ '/gestao-conteudo.html' | relative_url }}#duplicar-pagina), insira o shortcode e confira a listagem antes de publicar.
