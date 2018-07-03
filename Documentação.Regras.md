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
Para 