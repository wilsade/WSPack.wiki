4.0.3.3
* Opção para exportar as regras de documentação para arquivo json;
* Ajuste no menu de contexto no controle de definição de Template de Check-in;

4.0.2.1
* Melhorar a busca por projetos cadastrados na StartPage: Agora é possível fazer a busca também pelo título;
* Implementação para normalizar quebras de linhas ao salvar o documento. Disponível na tela de parâmetros do WSPack;

4.0.1.5
* Pequeno ajuste interno ao carregar projetos da solution;

4.0.1.3
* Ajuste na menu de Documentação que não abria;
* Ajuste ao abrir uma solution/projeto da Página inicial;
* Exibir Pastas na lista de itens do menu "Abrir solution/projeto da página inicial;

4.0.1.1
* Ajuste no CheckBox de "Itens recém abertos no início";
* Ajuste ao ler o arquivo de configuração da StartPage na inicialização do Visual Studio;
* Poder incluir uma pasta na lista de projetos da StartPage;

4.0.0.21
* Janela de Marcadores;
* Snippets;

4.0.0.20
* Prevenir que a inicialização do WSPack mude o Controle de fontes para TFS;
* Implementação da StartPage;

4.0.0.13
* Disponibilização para Visual Studio 2022;

3.0.8.x
* Na barra de ferramentas do WSPack, os botões referentes ao Controle de fontes (Source Control) serão contextuais conforme o tipo:
  * **TFS**: Source Control Explorer, Undo, Show History, Compare, CheckIn;
  * **GIT**: Repositório, Undo, Show History, Compare with Unmodified, Commit/Stash, Git Changes;
* Adicionado botão para **Alterar entre os Plugins de Controle de Fonte**: TFS ou GIT;
* Funcionalidades do TFS estarão desativadas se o Controle de Fonte for GIT;
* Criação de parâmetros para GIT:
  * Fazer Pull ao abrir uma solution;
  * Exibir um botão de Pull na Barra de Ferramentas do Solution Explorer;
* Opção para escolher o Controle de fonte ao iniciar o Visual Studio;
* Opção para Desconectar-se do servidor e Fechar o Visual Studio;

3.0.7.1
* Criação de Menu para Impressão das variáveis de ambiente;
* Menus para exibição de Logs de Atividade e Diagnóstico;

3.0.6.8
* Criação de botões de **navegação** no Source Control Explorer para:
  * Ir para o item anterior;
  * Ir para o próximo item;
  * Ir para um nível acima;
  * Ir para a Solution / Projeto na pasta selecionada;
* Otimização na funcionalidade **Localizar no TFS**;
* Opção para criação de um [Menu para o Source Control Explorer](https://github.com/wilsade/WSPack/wiki/Par%C3%A2metros:-Geral);

3.0.5.x
* Opções para reiniciar o VS (normal e Adm);
* Ajuste ao documentar classe com tipo genérico;
* Ajuste ao excluir um projeto da Página inicial;

3.0.4.x
* [Documentação](https://github.com/wilsade/WSPack/wiki/Documenta%C3%A7%C3%A3o)
  * Criação de macro: Words (All.ExceptLast);
  * Identificar membros cujo nome começa com @ (arroba);
  * Identificar qual regra documentou parâmetro do método;
* Mudança no atalho para 'Abrir Solution / Projeto' da página inicial;
* Melhoria na tela de 'Localizar um item' no Source Control Explorer;

3.0.3.X
* Opção para [Forçar codificação UTF-8 do documento ao salvar](https://github.com/wilsade/WSPack/wiki/Par%C3%A2metros:-Geral);

3.0.2.X
* Opção para fazer merge a partir do [History de um Changeset](https://github.com/wilsade/WSPack/issues/16);
* Otimização na busca e [uso de Resources existentes](https://github.com/wilsade/WSPack/issues/17) na Geração de resources;
* Tela para definir parâmetros de linha de comando do projeto;
* Tela para abrir uma Solution / Projeto previamente cadastrado na Página inicial;
* Inclusão de botão "Propriedades do projeto" na Toolbar;
* Ícone para o comando "Abrir o prompt de comando";
* Otimização da tela de Busca de itens no Source Control Explorer;
* Otimização do CSharpParser: extração de métodos e indicadores de fim de bloco;
* 3.0.2.28:
  * https://github.com/wilsade/WSPack/issues/18;

3.0.1.10
* Otimização da pesquisa de item no Solution Explorer;
* Opção para localizar um item no Source Control Explorer;
* Nova métrica: complexidade cognitiva;
* Ajuste na funcionalidade de Template com informações do Checkin;
* Opção para definir um diretório padrão no grupo de projetos da Página inicial;

3.0.0.29
* Opção para localizar um item a partir da janela do Solution Explorer;

3.0.0.27
* Ajuste na leitura de marcadores quando a solution é aberta na primeira vez;

3.x
* Compatibilização para Visual Studio 2019

2.0.0.93

* Ao documentar um Tipo, não verificar por Tipos no mesmo arquivo;
* Melhoria na performance ao verificar documentação no mesmo arquivo;
* Correção de exceção ao gerar documentação ([#13](https://github.com/wilsade/WSPack/issues/13));
* Correção de documentação de construtor logo após definição da classe ([#10](https://github.com/wilsade/WSPack/issues/10));
* Outras pequenas correções no módulo de documentação;
* Melhoria no "GET and OpenProject" no menu de contexto de Projetos da Startpage;
* Na Busca de Changeset, ao acessar via menu, verificar se a última pesquisa foi por changeset e já preencher a opção;