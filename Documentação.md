## Módulo responsável por auxiliar na geração de summary do código fonte C#.

Principais vantagens:

* Identifica Tipos e Membros já documentados no mesmo arquivo;
* Recupera documentação dos Tipos bases e Interfaces;
* Criação de [regras](https://github.com/wilsade/WSPack/wiki/Documenta%C3%A7%C3%A3o.Regras) específicas para Tipos e Membros;
* Atualizar summary existentes:  
  Exclui "tags" incorretas (ex: parâmetros inexistentes);
***

### Ordem de prioridade:
A ordem de prioridade para geração do summary é:
1. Manter o summary existente;
2. Tipos e Membros que já existem no arquivo;
3. Membros presentes na herança/interfaces;
4. [Dicionário](https://github.com/wilsade/WSPack/wiki/Documenta%C3%A7%C3%A3o.Dicion%C3%A1rio);
4. [Regras](https://github.com/wilsade/WSPack/wiki/Documenta%C3%A7%C3%A3o.Regras);
