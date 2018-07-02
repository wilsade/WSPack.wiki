## Módulo responsável por auxiliar na geração de summary do código fonte C#.

Principais vantagens:

* Identifica Tipos e Membros já documentados no mesmo arquivo;
* Recupera documentação dos Tipos bases e Interfaces;
* Criação de regras específicas para Tipos e Membros;
* At
***

### Ordem de prioridade:
A ordem de prioridade para geração do summary é:
1. Tipos e Membros que já existem na classe;
2. Membros presentes na herança/interfaces;
3. Dicionário;
4. Regras;
