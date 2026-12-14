# Arquiitetura e tecnologias

O projeto foi desenvolvido utilizando o WordPress, a fim de aproveitar a familiaridade de membros da equipe de apoio administrativo com a plataforma. Assim, mesmo que a equipe responsável pelo desenvolvimento do site não esteja mais disponível, a equipe de apoio administrativo poderá realizar atualizações e manutenções no site sem dificuldades. No mais, a natureza do WordPress permite que o site seja escalável, caso haja necessidade de expansão futura.

Dentro do WordPress, a linguagem de programação é PHP, com o uso de HTML, CSS e JavaScript para a construção do front-end. O banco de dados utilizado é o MySQL. Para mais informações sobre a arquitetura do WordPress, consulte a documentação oficial em https://wordpress.org/support/article/architecture/.

## Listagem

### Tecnologias

- WordPress
- PHP
- HTML
- CSS
- JavaScript
- MySQL

### Plugins

- Advanced Custom Fields (ACF)
- The Icon Block

## Configurações do WordPress

Como base, utilizamos o tema Twenty Twenty-Five, que é o tema padrão do WordPress. A escolha do tema foi feita com base na simplicidade e na facilidade de manutenção, além de ser um tema responsivo, garantindo uma boa experiência de navegação em dispositivos móveis. Para facilitar a gestão de entidades e conteúdos, utilizamos o plugin Advanced Custom Fields (ACF), que permite a criação de campos personalizados para os tipos de postagens. Para ícones, utilizamos o plugin The Icon Block, que permite a inserção de ícones em blocos de conteúdo. Todos os ícones utilizados no site foram obtidos da biblioteca Lucide Icons, disponível em https://lucide.dev/.

As páginas de conteúdos utilizam shortcodes para exibir listas de entidades, como membros da equipe, projetos e publicações. Para isso, utilizamos código personalizado em PHP, que é adicionado ao arquivo functions.php do tema. O código PHP é responsável por buscar os dados no banco de dados e exibi-los na página de forma organizada e estilizada.

O menu do painel é organizado pelo arquivo `wp-content/mu-plugins/prh56-admin-menu.php`: os links de conteúdo seguem a ordem do site, os demais ficam em Administração, e Posts e Comentários são ocultados da barra lateral. Para alterar a ordem, ajuste as listas de slugs nesse arquivo. A organização não altera permissões nem remove conteúdo.

# Estrutura do site

O site é estruturado em páginas principais, que são acessíveis através do menu de navegação. As páginas principais incluem:

- **Início**: Página inicial do site, com informações gerais sobre o PRH-56 e links para as demais páginas;
- **Editais**: Listagem dos editais do PRH-56 e seus anexos;
- **Equipe**: Listagem dos membros da equipe;
- **Eventos**: Listagem dos eventos realizados e participados pelo PRH-56;
- **Notícias**: Listagem das notícias relacionadas ao projeto;
- **Pesquisas**: Listagem dos planos de trabalho atualmente e historicamente desenvolvidos no âmbito do PRH-56;
- **Publicações**: Listagem das publicações afiliadas ao PRH-56, incluindo artigos, livros e trabalhos acadêmicos;
- **Sobre**: História e contexto geral do PRH-56;

# Entidades personalizadas

Os campos que possuem "(WP)" no nome são campos padrão do WordPress, como título e data. Os demais campos são personalizados, criados com o plugin Advanced Custom Fields (ACF). Abaixo estão listadas as entidades personalizadas e seus respectivos campos.

## Edital

| Campo       | Tipo    | Descrição                                             |
| ----------- | ------- | ----------------------------------------------------- |
| titulo (WP) | Texto   | Título do edital                                      |
| subtitulo   | Texto   | Subtítulo do edital                                   |
| status      | Seletor | Status do edital (Em andamento, Cancelado, Encerrado) |

## Movimentação

| Campo       | Tipo                   | Descrição                              |
| ----------- | ---------------------- | -------------------------------------- |
| titulo (WP) | Texto                  | Título da movimentação                 |
| arquivo     | Arquivo                | Arquivo da movimentação                |
| edital      | Relacionamento<Edital> | Edital ao qual a movimentação pertence |

## Membro (Equipe)

O campo ACF **cargo** determina automaticamente a classificação do membro: `Discente` recebe o termo **Discente** e qualquer outro cargo válido recebe **Possível orientador**. Nos campos de pesquisa, o seletor de bolsista apresenta discentes e o de orientador apresenta possíveis orientadores. Relações já salvas são preservadas.

Para classificar membros cadastrados antes da instalação, acesse **Ferramentas → Classificação de membros** e selecione **Sincronizar membros**. A operação pode ser repetida e informa quais cadastros precisam de revisão por terem cargo vazio ou inválido. A classificação é mantida pelo arquivo `wp-content/mu-plugins/prh56-member-classification.php` e independe do tema ativo.

| Campo            | Tipo    | Descrição                                                               |
| ---------------- | ------- | ----------------------------------------------------------------------- |
| nome (Título WP) | Texto   | Nome do membro                                                          |
| cargo            | Seletor | Cargo do membro (Discente, Docente, Visitante, Gestão, Adminiistrativo) |
| curso            | Texto   | Curso do membro                                                         |
| area             | Seletor | Área ou linha de pesquisa do membro da equipe                           |
| laboratorio      | Texto   | Laboratório do membro da equipe                                         |
| linkedin         | URL     | Link para o perfil do LinkedIn do membro                                |
| lattes           | URL     | Link para o currículo Lattes do membro                                  |
| ano              | Texto   | Ano de ingresso do membro na equipe (`yyyy`)                            |

## Evento

| Campo         | Tipo  | Descrição                |
| ------------- | ----- | ------------------------ |
| titulo (WP)   | Texto | Título do edital         |
| descricao     | Texto | Descrição do edital      |
| local         | Texto | Local do evento          |
| inicio_evento | Data  | Data do início do evento |
| fim_evento    | Data  | Data do fim do evento    |

| conteudo | WYSIWYG | Conteúdo da notícia |
| data (WP) | Data | Data da notícia |

## Pesquisa

| Campo       | Tipo                   | Descrição                                      |
| ----------- | ---------------------- | ---------------------------------------------- |
| numero_anp  | Texto                  | Número do plano de trabalho                    |
| bolsista    | Relacionamento<Membro> | Bolsista responsável pelo plano de trabalho    |
| orientador  | Relacionamento<Membro> | Orientador responsável pelo plano de trabalho  |
| ciclo       | Texto                  | Ciclo do plano de trabalho (`mm/yyyy`)         |
| area        | Seletor                | Área ou linha de pesquisa do plano de trabalho |
| laboratorio | Texto                  | Laboratório responsável pelo plano de trabalho |

## Publicação

| Campo        | Tipo                   | Descrição                              |
| ------------ | ---------------------- | -------------------------------------- |
| titulo (WP)  | Texto                  | Título da publicação                   |
| conferencfia | Texto                  | Conferência ou periódico da publicação |
| areas        | Seletor                | Área da publicação                     |
| autores_prh  | Relacionamento<Membro> | Autores do PRH-56 da publicação        |
| link         | URL                    | Link para a publicação                 |
