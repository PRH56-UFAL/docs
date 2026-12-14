# Fluxo de cadastro e atualização de conteúdo

O fluxo de cadastro e atualização de conteúdo no site é realizado através do painel administrativo do WordPress, que pode ser acessado no endereço eletrônico https://ctec.ufal.br/grupo/prh56/wp-admin/.

## Criando um novo conteúdo

1. Acesse o painel administrativo do WordPress com suas credenciais.
2. No menu lateral, selecione a entidade que deseja cadastrar (Edital, Movimentação, Membro, Evento, Notícia, Pesquisa ou Publicação).
3. Clique em "Adicionar Novo" para criar um novo conteúdo.
4. Preencha o título e os campos personalizados do conteúdo, conforme necessário.
5. Clique em "Publicar" para salvar o conteúdo no site.

A seguir, detalhamos algumas especificidades de entidades.

### Edital e movimentação

Siga os passos acima para cadastrar um novo edital. Para cadastrar uma movimentação, selecione o edital ao qual a movimentação pertence no campo de relacionamento.

### Notícia

Para definir a imagem destacada da notícia, utilize o campo "Imagem destacada" no painel administrativo do WordPress. A imagem destacada será exibida na listagem de notícias e na página individual da notícia.

### Membro

Deve ser inserida uma imagem de perfil no campo "Foto" na lateral direita do painel administrativo do WordPress. A imagem será exibida na listagem de membros.

## Atualizando um conteúdo existente

1. Acesse o painel administrativo do WordPress com suas credenciais.
2. No menu lateral, selecione a entidade que deseja atualizar (Edital, Movimentação, Membro, Evento, Notícia, Pesquisa ou Publicação).
3. Clique em "Todos os [Entidade]" para visualizar a lista de conteúdos existentes.
4. Clique no título do conteúdo que deseja atualizar.
5. Faça as alterações necessárias nos campos personalizados do conteúdo.
6. Clique em "Atualizar" para salvar as alterações no site.

## Criando uma nova página

### Método 1: Duplicando uma página existente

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

### Método 3 (EXCEÇÃO): Criando uma página de listagem de entidades

Para tal, será necessário criar um shortcode personalizado que busque e exiba os dados da entidade desejada, o que pode ser feito através do editor de código do tema. Este método é mais avançado e requer conhecimento em PHP e na estrutura do WordPress.

1. Configure o repositório Git do projeto localmente, conforme descrito no guia de desenvolvimento em [README.md](../README.md).
2. Crie o shortcode personalizado (exemplo: `[lista_entidades]`) no editor de código do tema, seguindo as melhores práticas de programação em PHP.
3. Importe o shortcode no arquivo `functions.php` do tema ativo.
4. Teste o shortcode em uma página de teste para garantir que ele funcione corretamente:
5. Crie uma nova página de teste no painel administrativo do WordPress.
6. Insira o shortcode `[lista_entidades]` no conteúdo da página.
7. Visualize a página para verificar se a listagem das entidades está sendo exibida corretamente.
8. Sincronize as alterações com o repositório remoto.
9. No ambiente de produção, crie uma nova página utilizando o método 1 deste guia e insira o shortcode `[lista_entidades]` no conteúdo da página para exibir a listagem das entidades desejadas.
