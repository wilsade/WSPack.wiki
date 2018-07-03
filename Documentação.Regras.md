## Definição de regras personalizadas para documentar Tipos e Membros
* Regras para Tipos: Classes, Interfaces, Enumerados, Structs, Delegates, All (todos);
* Regras para Membros: Propriedades, Métodos, Eventos, Campos, Construtores, Parâmetros, All (todos);
* Regras criadas primeiro têm prioridade sobre as demais regras:  
  Posteriormente, é possível alterar a ordem de prioridade.

É possível, por exemplo, definir uma regra caso determinado Tipo/Membro tenha um **nome** que comece com determinado prefixo ou seja igual a uma expressão. Segue abaixo as possíveis condições:
* Equals: igual a (palavra inteira);
* StartsWith: começa com;
* EndsWith: termina com;
* Contains: contém;
* Regex: defina uma expressão regular;

Em todas as condições, é possível informar se a regra irá ignorar ou não maiúsculas/minúsculas.
***
### Geração do summary
É possível definir macros para geração de:
* Summary;
* Valor de Retorno/Value (quando aplicável);
* Remarks;
***
### Macros
As macros dividem-se em grupos e subgrupos e podem ser usadas tanto para Tipos ou membros.  
Segue abaixo os grupos com suas respectivas macros:
1. **Default**: Grupo padrão. É válido tanto para Tipos quanto para Membros:
* End: Local onde o cursor irá ficar ao gerar o summary;
* RuleName: Nome da regra;
* Environment.UserName: Nome do usuário;
* Environment.MachineName: Nome da computador;
* DateTime.Now: Data/Hora;
* DateTime.Now.ToShortDateString(): Data;
* DateTime.Now.ToShortTimeString(): Hora;
2. **ElementName**: Macros que se aplicam ao nome do elemento. É válido tanto para Tipos quanto para Membros:
* Element.Name: Nome do elemento que está sendo documentado;
* Element.FullName: Nome completo do elemento que está sendo documentado;