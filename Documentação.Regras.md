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
<table>
<tr>
  <th>Nome da macro</th>
  <th>Descrição</th>
</tr>
<tr>
  <td>End</td>
  <td>Local onde o cursor irá ficar ao gerar o summary</td>
</tr>
<tr>
  <td>RuleName</td>
  <td>Nome da regra</td>
</tr>
<tr>
  <td>Environment.UserName</td>
  <td>Nome do usuário</td>
</tr>
<tr>
  <td>Environment.MachineName</td>
  <td>Nome do computador</td>
</tr>
<tr>
  <td>DateTime.Now</td>
  <td>Data/Hora</td>
</tr>
<tr>
  <td>DateTime.Now.ToShortDateString()</td>
  <td>Data</td>
</tr>
<tr>
  <td>DateTime.Now.ToShortTimeString()</td>
  <td>Hora</td>
</tr>
</table>

2. **ElementName**: Macros que se aplicam ao nome do elemento. É válido tanto para Tipos quanto para Membros:
<table>
<tr>
  <th>Nome da macro</th>
  <th>Descrição</th>
</tr>
<tr>
  <td>Element.Name</td>
  <td>Nome do elemento que está sendo documentado</td>
</tr>
<tr>
  <td>Element.FullName</td>
  <td>Nome completo do elemento que está sendo documentado</td>
</tr>
</table>
2.1. Subgrupo <b>Words</b>. Separação das palavras presentes no nome através de espaços.<br/>
A separação é feita conforme cada inicial maiúscula.<br/><br/>
<table style="width:100%">
<tr>
  <th>Nome da macro</th>
  <th>Descrição</th>
</tr>
<tr>
  <td>ElementName.All</td>
  <td>Cada palavra do nome</td>
</tr>
<tr>
  <td>ElementName.All.LowerCase</td>
  <td>Cada palavra do nome: inicial minúscula</td>
</tr>
<tr>
  <td>ElementName.All.FirstUpperCase</td>
  <td>Cada palavra do nome: primeira palavra com inicial maiúscula</td>
</tr>
<tr>
  <td>ElementName.All.ExceptFirst</td>
  <td>Cada palavra do nome a partir da segunda palavra</td>
</tr>
<tr>
  <td>ElementName.All.ExceptFirstLowerCase</td>
  <td>Cada palavra do nome a partir da segunda palavra: inicial minúscula</td>
</tr>
<tr>
  <td>ElementName.First.UpperCase</td>
  <td>Primeira palavra: inicial maiúscula</td>
</tr>
<tr>
  <td>ElementName.First.LowerCase</td>
  <td>Primeira palavra: inicial minúscula</td>
</tr>
<tr>
  <td>ElementName.Second.UpperCase</td>
  <td>Segunda palavra: inicial maiúscula</td>
</tr>
<tr>
  <td>ElementName.Second.LowerCase</td>
  <td>Segunda palavra: inicial minúscula</td>
</tr>
<tr>
  <td>ElementName.Last.UpperCase</td>
  <td>Última palavra: inicial maiúscula</td>
</tr>
<tr>
  <td>ElementName.Last.LowerCase</td>
  <td>Última palavra: inicial minúscula</td>
</tr>
<tr>
  <td>ElementName.BetweenFirstAndLast.UpperCase</td>
  <td>Entre a primeira e última palavra: inicial maiúscula</td>
</tr>
<tr>
  <td>ElementName.BetweenFirstAndLast.LowerCase</td>
  <td>Entre a primeira e última palavra: inicial minúscula</td>
</tr>
</table>
<br/>

3. <b>DeclaringTypeName</b>: Verifica o tipo que declara o membro. Logicamente, este grupo é válido apenas para membros.<br/>
<table style="width:100%">
<tr>
  <th>Nome da macro</th>
  <th>Descrição</th>
</tr>
<tr>
  <td>DeclaringType.Name</td>
  <td>Nome do tipo que declara o membro</td>
</tr>
<tr>
  <td>DeclaringType.Name.See</td>
  <td>Nome do tipo que declara o membro com a tag See</td>
</tr>
<tr>
  <td>DeclaringType.FullName</td>
  <td>Nome completo do tipo que declara o membro</td>
</tr>
<tr>
  <td>DeclaringType.FullName.See</td>
  <td>Nome completo do tipo que declara o membro com a tag See</td>
</tr>
</table>
3.1. Subgrupo <b>Words</b>. Separação das palavras presentes no nome através de espaços.<br/>
A separação é feita conforme cada inicial maiúscula.<br/><br/>
<table style="width:100%">
<tr>
  <th>Nome da macro</th>
  <th>Descrição</th>
</tr>
<tr>
  <td>DeclaringTypeName.All</td>
  <td>Cada palavra do nome</td>
</tr>
<tr>
  <td>DeclaringTypeName.All.LowerCase</td>
  <td>Cada palavra do nome: inicial minúscula</td>
</tr>
<tr>
  <td>DeclaringTypeName.All.FirstUpperCase</td>
  <td>Cada palavra do nome: primeira palavra com inicial maiúscula</td>
</tr>
<tr>
  <td>DeclaringTypeName.All.ExceptFirst</td>
  <td>Cada palavra do nome a partir da segunda palavra</td>
</tr>
<tr>
  <td>DeclaringTypeName.All.ExceptFirstLowerCase</td>
  <td>Cada palavra do nome a partir da segunda palavra: inicial minúscula</td>
</tr>
<tr>
  <td>DeclaringTypeName.First.UpperCase</td>
  <td>Primeira palavra: inicial maiúscula</td>
</tr>
<tr>
  <td>DeclaringTypeName.First.LowerCase</td>
  <td>Primeira palavra: inicial minúscula</td>
</tr>
<tr>
  <td>DeclaringTypeName.Second.UpperCase</td>
  <td>Segunda palavra: inicial maiúscula</td>
</tr>
<tr>
  <td>DeclaringTypeName.Second.LowerCase</td>
  <td>Segunda palavra: inicial minúscula</td>
</tr>
<tr>
  <td>DeclaringTypeName.Last.UpperCase</td>
  <td>Última palavra: inicial maiúscula</td>
</tr>
<tr>
  <td>DeclaringTypeName.Last.LowerCase</td>
  <td>Última palavra: inicial minúscula</td>
</tr>
<tr>
  <td>DeclaringTypeName.BetweenFirstAndLast.UpperCase</td>
  <td>Entre a primeira e última palavra: inicial maiúscula</td>
</tr>
<tr>
  <td>DeclaringTypeName.BetweenFirstAndLast.LowerCase</td>
  <td>Entre a primeira e última palavra: inicial minúscula</td>
</tr>
</table>
<br/>
4. <b>ElementType</b>: Informações sobre o Tipo do elemento (ex: int, string, bool). Válido apenas para Membros.
<br/>
<table>
<tr>
  <th>Nome da macro</th>
  <th>Descrição</th>
</tr>
<tr>
  <td>TypeName</td>
  <td>Nome do tipo</td>
</tr>
<tr>
  <td>TypeName.See</td>
  <td>Nome do tipo com a tag see</td>
</tr>
<tr>
  <td>TypeFullName</td>
  <td>Nome completo do tipo</td>
</tr>
<tr>
  <td>TypeFullName.See</td>
  <td>Nome completo do tipo com a tag see</td>
</tr>
</table>
<hr/>
<h3>Exemplos</h3>
<p><b>Propriedades</b> booleanas</p>
<img src="https://i.imgur.com/JdNYvbh.png">
<img src="https://i.imgur.com/o2Sigt9.gif">
<hr/>