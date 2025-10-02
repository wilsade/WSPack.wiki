## Alterações no registro
* **Desabilitar visualização de membros no Solution Explorer**: Desativa as setinhas **(>)** que exibem os membros da classe;
  * Valor default: **false**;

## Editor
* **Editor de texto**: Informe o editor de texto que será usado nos comandos do WSPack;
#### Forçar codificação UTF-8 do documento ao salvar
Ao salvar um documento, é possível forçar a codificação (_Encoding_) para **UTF-8 (Bom)**.
* **Habilitar**: Habilita o recurso;
  * Valor default: **false**;
* **Extensões válidas**: Apenas arquivos com estas extensões terão sua codificação alterada. Separe as extensões por ; (ponto e vírgula).
  * Exemplo: `cs; xml`;
  * Se configurada extensão `java`, a codificação será UTF-8 (**sem** Bom);
#### Formatação do documento ao salvar
Ao salvar um documento, é possível disparar automaticamente o comando **Format Document** do Visual Studio.
* **Habilitar**: Habilita o recurso;
  * Valor default: **false**;
* **Extensões válidas**: Apenas arquivos com estas extensões serão formatados. Separe as extensões por ; (ponto e vírgula).
  * Exemplo: `cs; xml`;
* **Normalização de quebras de linha**: Ao salvar o documento, é possível normalizar as quebras de linhas conforme a opção selecionada:
  * CRLF: Carriage Return + Line Feed. Representação: \r\n (Windows);
  * LF: Line Feed. Representação: \n (Linux e macOS);
  * CR: Carriage Return. Representação: \r (macOS clássico, obsoleto);

## Outros
* **Arquivos de configuração**: Informe o caminho onde serão salvos os arquivos de configuração gerados pelo WSPack;

## Página inicial
* **Exibir / Esconder automaticamente**: Exibir / Esconder a página inicial do WSPack ao Fechar / Abrir uma Solution;
  * Valor default: **false**;

## TFS (Team Foundation Server)
* **Abrir tela de merge após Check-in**: Exibe uma janela do **WSPack** para auxiliar no merge:
  * Esta tela já trás selecionado automaticamente o número do Changeset cujo check-in acabou de ser realizado;
  * Também disponível após utilizar a **Busca por Changesets**;
  * Este recurso não funciona caso o projeto do TFS esteja configurado para utilizar o **Gated Check-in**;
  * Valor default: **false**;
* **Usar menu na Barra de ferramentas do Source Control Explorer**: A fim de condensar os botões da **Barra de ferramentas** do Source Control Explorer, é possível criar um menu para agrupar boa parte desses botões;
  * Valor default: **false**; 