## Definição dos parâmetros para documentação

### Geral
* **Exibir aviso ao documentar um elemento**  
Ao documentar um Tipo ou Membro, exibir informações no painel Output do "WSPack" sobre qual regra foi responsável pela documentação.

* **Gerar documentação ao digitar ///**  
Intercepta a digitação de /// e insere o summary conforme definição dos parâmetros.  
Default: true
* **Local do arquivo de configuração**  
Definir diretório para salvar o arquivo de configuração.  
Default: LocalAppData
* **Procurar documentação no próprio arquivo**  
 Suponha que já exista um parâmetro `CodPessoa` com summary `Código da pessoa` em algum método.  
 Ao documentar qualquer outro membro cujo nome seja `CodPessoa`, automaticamente, será incluído o summary da primeira ocorrência de `CodPessoa`.  
Default: true
* **Procurar documentação nos Tipos 'bases'**  
 Ao gerar summary da classe, verifica na herança e implementações de interface se já existe summary do membro que está sendo documentado. Se já existir, o summary é automaticamente preenchido.  
Default: true
***
### Gerar summary para Argumentos genéricos
* **Presentes em Tipos**  
  Ao documentar um Tipo que tenha argumentos genéricos, gerar a tag 'typeram'  
  Default: true
* **Presentes em Membros**  
  Ao documentar um Membro que tenha argumentos genéricos, gerar a tag 'typeram'  
  Default: true
***
### Summary default  
  Caso nenhuma regra seja encontrada, é possível definir macros a serem utilizadas para documentação de Tipos ou Membros.  
  Default: $(Element.Name)
* **Summary padrão para Membros**
* **Summary padrão para Tipos**
